# 第六章：资源系统（Resource System）

## 6.1 概述

资源系统是 FastMCP 对 MCP 协议 `resources/read` 和 `resources/list` 接口的实现。与工具系统面向"操作"不同，资源系统面向"数据"——它将文件、数据库查询结果、HTTP 响应等数据源抽象为 URI 可寻址的资源。资源系统的代码位于 `src/fastmcp/resources/` 目录，包含四个模块：`resource.py`（基类与结果类型）、`function_resource.py`（函数资源与装饰器）、`template.py`（URI 模板与动态资源）、`types.py`（内置资源类型）。

下图展示了资源系统的完整类层次结构：

![D06_01 Resource 类层次](../diagrams/D06_01_resource_class_hierarchy.svg)

## 6.2 类层次结构

### 6.2.1 Resource 基类

`Resource`（定义于 `resources/resource.py`）继承自 `FastMCPComponent`，定义了资源的核心模型：

```python
class Resource(FastMCPComponent):
    KEY_PREFIX: ClassVar[str] = "resource"

    uri: AnyUrl            # 资源 URI（Pydantic AnyUrl，host_required=False）
    name: str              # 资源名称（默认从 URI 推导）
    mime_type: str          # MIME 类型（默认 "text/plain"）
    annotations: Annotations | None  # MCP 资源注解
    auth: AuthCheck | list[AuthCheck] | None  # 授权检查
```

`Resource` 的 `key` 属性格式为 `resource:{uri}@{version}`，与工具使用名称不同，资源使用完整 URI 作为标识。

`Resource.read()` 是需子类覆盖的方法（raises `NotImplementedError`），返回 `str | bytes | ResourceResult`。`Resource._read()` 是服务器入口点，处理后台任务路由后调用 `read()` 并通过 `convert_result()` 转换结果。

### 6.2.2 ResourceContent 与 ResourceResult

`ResourceContent`（定义于 `resources/resource.py`）是资源内容的原子单元，负责自动序列化：

```python
class ResourceContent(pydantic.BaseModel):
    content: str | bytes
    mime_type: str | None = None
    meta: dict[str, Any] | None = None
```

构造函数的自动序列化规则：
- `str` → 直接传递，MIME 默认 `text/plain`
- `bytes` → 直接传递，MIME 默认 `application/octet-stream`
- 其他类型（`dict`、`list`、`BaseModel`）→ 通过 `pydantic_core.to_json()` 序列化为 JSON 字符串，MIME 默认 `application/json`

`ResourceResult` 是资源读取的规范结果类型，包含 `contents: list[ResourceContent]` 和可选的 `meta`。其构造函数接受 `str`、`bytes` 或 `list[ResourceContent]`，并通过 `_normalize_contents()` 统一转换。

`ResourceContent.to_mcp_resource_contents()` 将内容转换为 MCP 协议类型：`str` → `TextResourceContents`，`bytes` → `BlobResourceContents`（Base64 编码）。

### 6.2.3 FunctionResource

`FunctionResource`（定义于 `resources/function_resource.py`）是最常用的资源子类，持有 `fn: Callable[..., Any]` 字段。它实现了延迟加载模式：函数仅在 `read()` 时调用，列出资源时不会触发数据加载。

```python
async def read(self) -> str | bytes | ResourceResult:
    if is_coroutine_function(self.fn):
        result = await self.fn()
    else:
        result = await call_sync_fn_in_threadpool(self.fn)
        if inspect.isawaitable(result):
            result = await result

    if isinstance(result, Resource):
        return await result.read()  # 递归读取

    return result
```

注意 `self.fn` 已经被 `without_injected_parameters()` 包装，DI 参数在调用时自动解析。如果函数返回另一个 `Resource` 对象，`FunctionResource` 会递归读取它。

以下时序图描绘了从 `_read()` 入口到最终返回 `ResourceResult` 的完整调用链：

![D06_03 资源读取时序](../diagrams/D06_03_resource_read_sequence.svg)

`FunctionResource.from_function()` 的处理流程：

1. 提取函数名、文档字符串
2. 规范化 `TaskConfig`
3. 处理可调用类和 `staticmethod`
4. `transform_context_annotations()` → `without_injected_parameters()` 进行 DI 转换
5. 解析 MIME 类型（`resolve_ui_mime_type()` 处理 `ui://` 协议的特殊 MIME）
6. 构建 `FunctionResource` 实例

### 6.2.4 内置资源类型

`types.py` 提供了五种具体资源实现：

- **`TextResource`**：静态文本内容，持有 `text: str`
- **`BinaryResource`**：静态二进制内容，持有 `data: bytes`
- **`FileResource`**：从文件系统读取，使用 `anyio.Path` 实现异步 I/O。支持通过 `is_binary=True` 显式按二进制模式读取；当前实现中还包含基于 `mime_type` 的推断逻辑。路径必须是绝对路径
- **`HttpResource`**：从 HTTP 端点获取内容，使用 `httpx.AsyncClient`
- **`DirectoryResource`**：列出目录中的文件，支持递归和 glob 模式过滤

## 6.3 资源模板系统

### 6.3.1 ResourceTemplate 基类

`ResourceTemplate`（定义于 `resources/template.py`）继承自 `FastMCPComponent`（而非 `Resource`），用于根据 URI 模板动态创建资源。核心字段：

```python
class ResourceTemplate(FastMCPComponent):
    KEY_PREFIX: ClassVar[str] = "template"

    uri_template: str          # URI 模板，如 "weather://{city}/current"
    mime_type: str
    parameters: dict[str, Any]  # 参数的 JSON Schema
    annotations: Annotations | None
    auth: AuthCheck | list[AuthCheck] | None
```

### 6.3.2 URI 模板匹配

模板匹配涉及三个函数（均在 `template.py` 中）：

**`build_regex(template)`**：将 URI 模板转换为正则表达式。处理三种变量语法：
- `{var}` → `(?P<var>[^/]+)` — 匹配单个路径段
- `{var*}` → `(?P<var>.+)` — 通配符，匹配多个路径段
- `{?var1,var2}` → 移除（查询参数不参与路径匹配）

**`extract_query_params(uri_template)`**：通过正则 `\{\?([^}]+)\}` 提取 RFC 6570 查询参数名。

**`match_uri_template(uri, uri_template)`**：完整的匹配流程：
1. 将 URI 拆分为路径部分和查询字符串
2. 使用 `build_regex()` 生成的正则匹配路径部分
3. 如果路径匹配成功，提取命名组作为路径参数
4. 解析查询字符串，提取模板声明的查询参数
5. 合并路径参数和查询参数返回

`ResourceTemplate.matches(uri)` 委托给 `match_uri_template()`。

下图展示了 `match_uri_template()` 的完整匹配流程：

![D06_02 模板匹配流程](../diagrams/D06_02_template_matching.svg)

### 6.3.3 FunctionResourceTemplate

`FunctionResourceTemplate` 继承 `ResourceTemplate`，持有 `fn: Callable[..., Any]` 字段。

**`from_function()` 的验证逻辑**：

1. 拒绝 `*args`（但允许 `**kwargs`，因为 URI 会定义参数名）
2. 提取路径参数和查询参数集合
3. 调用 `without_injected_parameters(fn)` 获取用户签名 `wrapper_fn`（后续验证基于此签名）
4. 验证：必需函数参数 ⊆ 路径参数
5. 验证：查询参数必须是可选参数（有默认值）
6. 验证：所有 URI 参数 ⊆ 函数参数（除非函数有 `**kwargs`）
7. 生成参数 Schema：`get_cached_typeadapter(wrapper_fn).json_schema()` → `compress_schema()`
8. 对 `wrapper_fn` 应用 `validate_call` 进行运行时类型强制

补充约束：`FunctionResourceTemplate.from_function()` 要求 URI 模板本身至少包含一个参数。如果函数有用户参数，但 URI 仍是固定地址（例如 `data://config`），创建流程最终会抛出 `ValueError("URI template must contain at least one parameter")`，而不是把它当作可调用的模板资源。

**`read()` 的类型强制**：

`FunctionResourceTemplate.read()` 包含显式的类型强制逻辑，因为 URI 参数作为字符串到达。对于类型注解为 `int`、`float`、`bool` 的参数，框架自动进行类型转换：

```python
if annotation is int:
    kwargs[param_name] = int(param_value)
elif annotation is float:
    kwargs[param_name] = float(param_value)
elif annotation is bool:
    # 支持 "true"/"1"/"yes" 和 "false"/"0"/"no"
```

**`_read()` 的优化**：`FunctionResourceTemplate` 重写了 `_read()`，跳过临时 `Resource` 创建直接调用 `read()`，这比基类的 `create_resource()` → `resource.read()` 路径更高效。

下图总结了 `from_function()` 的验证步骤和分支逻辑：

![D06_05 模板验证流程](../diagrams/D06_05_template_from_function_validation.svg)

## 6.4 资源装饰器

`@resource` 装饰器（定义于 `function_resource.py`）要求必须提供 URI 参数：`@resource("data://config")`。需要区分两条路径：

- **standalone `@resource`**：在默认的 `"function"` 模式下只附加 `ResourceMeta`，真正的组件分类延迟到后续 `add_resource()` 注册阶段；只有已弃用的 `"object"` 模式才会在装饰当下直接创建 `FunctionResource` 或 `FunctionResourceTemplate`
- **`LocalProvider` / `FastMCP` 注册阶段**：`add_resource()` 会根据 URI 和函数签名自动判断注册为 `FunctionResource` 还是 `FunctionResourceTemplate`

两条路径共享的核心判定条件如下：

```python
has_uri_params = "{" in uri and "}" in uri
wrapper_fn = without_injected_parameters(fn)
has_func_params = bool(inspect.signature(wrapper_fn).parameters)

if has_uri_params or has_func_params:
    return ResourceTemplate.from_function(fn, uri_template=uri, ...)
else:
    return FunctionResource.from_function(fn, metadata=resource_meta)
```

即：如果 URI 包含模板变量，或函数有用户参数（排除注入参数后），注册流程会优先走模板资源分支；但模板资源最终仍要求 URI 模板至少包含一个参数，因此“固定 URI + 普通函数参数”会在创建阶段报错，而不是变成可调用模板资源。

下图归纳了装饰器根据 URI 和函数签名选择资源类型的分类决策：

![D06_06 装饰器分类](../diagrams/D06_06_resource_decorator_classification.svg)

## 6.5 Resource.convert_result() 与 MIME 传播

`Resource.convert_result()` 在转换原始返回值时，对 `str` 和 `bytes` 类型会将资源自身的 `mime_type` 和组件级 `meta`（如 MCP Apps 的 CSP 权限）传播到 `ResourceContent` 中。这确保 `ui://` 资源等具有非默认 MIME 类型的资源在响应中携带正确的内容类型。

`ResourceTemplate.convert_result()` 的实现更简单，不传播 MIME 类型，直接使用 `ResourceResult` 的默认规范化。

下图对比了 `Resource` 与 `ResourceTemplate` 两条 `convert_result()` 内容分发路径：

![D06_04 内容分发](../diagrams/D06_04_resource_content_dispatch.svg)

## 6.6 小结

资源系统通过 `Resource` / `FunctionResource` 处理静态和函数资源，通过 `ResourceTemplate` / `FunctionResourceTemplate` 处理动态 URI 模板资源。URI 模板匹配支持 RFC 6570 子集（路径变量、通配符、查询参数），并在运行时进行类型强制。`ResourceContent` 和 `ResourceResult` 提供了统一的内容封装和自动序列化，而资源装饰器会结合 URI 模板和函数签名选择资源类型；如果走模板路径，URI 仍必须至少包含一个占位参数。
