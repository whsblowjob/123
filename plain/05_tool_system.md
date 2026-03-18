# 第五章 · 工具系统（Tool System）

## 5.1 概述

FastMCP 的工具系统将 Python 函数转化为符合 MCP 协议的可调用工具。它负责从函数签名自动生成 JSON Schema、运行时参数验证、同步/异步执行调度、超时控制以及结构化输出序列化。核心代码分布在 `src/fastmcp/tools/` 目录下：`tool.py`（基类与结果类型）、`function_tool.py`（函数工具与装饰器）、`function_parsing.py`（函数解析与 Schema 生成）、`tool_transform.py`（工具变换）。

## 5.2 Tool 基类

### 5.2.1 字段定义

`Tool`（定义于 `tools/tool.py`）继承自 `FastMCPComponent`（定义于 `utilities/components.py`），后者提供通用组件字段（`name`、`version`、`title`、`description`、`icons`、`tags`、`meta`、`task_config`）。`Tool` 在此基础上扩展了工具特有的字段。下图展示了 Tool / FunctionTool / TransformedTool 的继承结构：

![D05_01 Tool 类层次](../diagrams/D05_01_tool_class_hierarchy.svg)

```python
class Tool(FastMCPComponent):
    KEY_PREFIX: ClassVar[str] = "tool"

    parameters: dict[str, Any]           # 输入参数的 JSON Schema
    output_schema: dict[str, Any] | None # 输出的 JSON Schema（可选）
    annotations: ToolAnnotations | None  # MCP 工具注解（readOnlyHint 等）
    execution: ToolExecution | None      # SEP-1686 任务执行配置
    serializer: ToolResultSerializerType | None  # 已弃用的自定义序列化器
    auth: AuthCheck | list[AuthCheck] | None     # 授权检查（SkipJsonSchema 排除）
    timeout: float | None                # 执行超时（秒）
```

`parameters` 存储输入参数的完整 JSON Schema（由 `ParsedFunction` 自动生成），`output_schema` 存储输出 Schema（MCP 规范要求必须是对象类型）。`annotations` 是 MCP 协议的 `ToolAnnotations`，包含 `title`、`readOnlyHint`、`destructiveHint` 等元信息。`execution` 是 SEP-1686 定义的任务执行模式声明（`ToolExecution(taskSupport=...)`）。`serializer` 字段已弃用，推荐直接返回 `ToolResult` 控制序列化。`auth` 支持单个或多个 `AuthCheck` 授权检查函数。`timeout` 以秒为单位设置执行超时。

`Tool` 还有一个 `@model_validator` 验证器 `_validate_tool_name()`，调用 MCP SDK 的 `validate_and_warn_tool_name()` 对工具名称进行 SEP-986 规范验证。

### 5.2.2 `Tool.from_function()` — 工厂方法

`Tool.from_function()` 是一个纯委托方法，接受 `fn` 和所有配置参数，内部导入 `FunctionTool` 并调用 `FunctionTool.from_function()`：

```python
@classmethod
def from_function(cls, fn, *, name=None, version=None, ...):
    from fastmcp.tools.function_tool import FunctionTool
    return FunctionTool.from_function(fn=fn, name=name, ...)
```

这种设计避免了循环导入——`tool.py` 不直接导入 `function_tool.py`，只在方法体内延迟导入。

### 5.2.3 `Tool._ensure_tool()` — 可调用对象归一化

`_ensure_tool()` 是将任意可调用对象转换为 `Tool` 实例的入口，被 `Tool.from_tool()`、`FastMCPApp.add_tool()` 和 `TransformedTool.from_tool()` 调用。注意 `LocalProvider.add_tool()` 不经由 `_ensure_tool()`，而是使用相似但独立的内联分派逻辑（直接检查 `isinstance(tool, Tool)` → 检查 `ToolMeta` → `Tool.from_function()`）：

```python
@classmethod
def _ensure_tool(cls, tool: Tool | Callable[..., Any]) -> Tool:
    if isinstance(tool, Tool):
        return tool  # 已经是 Tool，直接返回

    from fastmcp.decorators import get_fastmcp_meta
    from fastmcp.tools.function_tool import FunctionTool, ToolMeta

    fmeta = get_fastmcp_meta(tool)
    if isinstance(fmeta, ToolMeta):
        # 函数携带 @tool 装饰器元数据，使用元数据构造
        return FunctionTool.from_function(tool, metadata=fmeta)

    # 裸函数，直接从函数签名推导
    return cls.from_function(tool)
```

关键路径：先检查 `__fastmcp__` 属性是否是 `ToolMeta`，如果是则带元数据创建；否则作为裸函数创建。这使得 `@tool` 装饰过的函数和普通函数都能注册为工具。下图展示了从 `@tool` 装饰到 LocalProvider 注册的完整流程：

![D05_02 注册流程](../diagrams/D05_02_tool_registration_flow.svg)

### 5.2.4 `Tool._run()` 与 `Tool.run()`

服务器不直接调用 `run()`，而是调用 `_run()`。`_run()` 是后台任务路由的入口点：

```python
async def _run(self, arguments, task_meta=None):
    from fastmcp.server.tasks.routing import check_background_task

    task_result = await check_background_task(
        component=self, task_type="tool",
        arguments=arguments, task_meta=task_meta,
    )
    if task_result:
        return task_result  # CreateTaskResult — 任务已提交到 Docket

    return await self.run(arguments)  # 同步执行路径
```

`_run()` 有两个 `@overload` 签名：`task_meta=None` 返回 `ToolResult`，`task_meta=TaskMeta` 返回 `CreateTaskResult`。`check_background_task()` 根据组件的 `task_config`（`"forbidden"` / `"optional"` / `"required"`）和请求的 `task_meta` 决定是否提交后台任务。

`run()` 在基类中抛出 `NotImplementedError`，由子类实现。

下图展示了 `call_tool` 的错误分支与对外暴露策略：

![D05_05 call_tool 错误处理](../diagrams/D05_05_call_tool_error_handling.svg)

### 5.2.5 `Tool.convert_result()` — 结果转换

`convert_result()` 将原始返回值转换为 `ToolResult`，其决策逻辑：

1. **返回 `ToolResult`** → 直接透传
2. **返回 Prefab UI 类型**（`PrefabApp` / `PrefabComponent`）→ 调用 `_prefab_to_tool_result()` 包装
3. **返回 `ContentBlock` / `Image` / `Audio` / `File` 且无 `output_schema`** → 仅生成 `content`，`structured_content=None`（对于 list/tuple，此分支仅检查其中是否包含 `ContentBlock`，不检查 `Image`/`Audio`/`File`）
4. **有 `output_schema` 且标记了 `x-fastmcp-wrap-result`** → `structured_content={"result": structured}`
5. **有 `output_schema` 无包装标记** → `structured_content=serialized_value`
6. **无 `output_schema` + 可序列化为 `dict`** → `structured_content=dict`
7. **无 `output_schema` + 非 dict** → 仅 `content`

在步骤 4–6 中，结构化输出的序列化使用 `pydantic_core.to_jsonable_python(raw_value)` 将原始返回值转换为 JSON 可表示的 Python 对象。如果序列化失败抛出 `PydanticSerializationError`，则放弃结构化输出，回退为仅包含 `content` 的 `ToolResult`：

```python
try:
    structured = pydantic_core.to_jsonable_python(raw_value)
except pydantic_core.PydanticSerializationError:
    return ToolResult(content=content)
```

这一兜底分支确保即使返回值无法被 Pydantic 序列化为结构化输出，工具调用也不会失败，而是优雅降级为纯文本内容响应。

## 5.3 ToolResult — 统一结果类型

### 5.3.1 结构定义

`ToolResult`（定义于 `tool.py`）是 Pydantic `BaseModel`，包含三个字段：

```python
class ToolResult(BaseModel):
    content: list[ContentBlock]          # 非结构化内容块列表
    structured_content: dict[str, Any] | None  # 结构化输出（必须是 dict）
    meta: dict[str, Any] | None          # 运行时元数据
```

构造函数接受灵活输入：`content` 可以是 `list[ContentBlock]` 或任何值（自动转换），`structured_content` 必须最终为 `dict` 或 `None`。当 `content is None and structured_content is None` 时抛出 `ValueError`。当 `content is None` 时用 `structured_content` 的值生成 `content`。

`structured_content` 在构造时经过 `pydantic_core.to_jsonable_python()` 序列化，如果结果不是 `dict` 类型则抛出 `ValueError`。

### 5.3.2 `to_mcp_result()` — 协议转换

```python
def to_mcp_result(self):
    if self.meta is not None:
        return CallToolResult(
            structuredContent=self.structured_content,
            content=self.content,
            _meta=self.meta,
        )
    if self.structured_content is None:
        return self.content  # 仅返回 content 列表
    return self.content, self.structured_content  # 返回元组
```

返回类型取决于是否有 `meta` 和 `structured_content`：有 `meta` 时返回完整的 `CallToolResult` 对象，否则根据 `structured_content` 是否存在返回列表或元组。

下图展示了 `ToolResult` 与 `structured_content` 的输出决策流程：

![D05_06 结果输出流程](../diagrams/D05_06_tool_result_output.svg)

## 5.4 `_convert_to_content()` — 结果序列化逻辑

`_convert_to_content()`（定义于 `tool.py`）将任意返回值转换为 `list[ContentBlock]`：

- `None` → `[]`（空列表）
- **非 list/tuple 的单个值** → `[_convert_to_single_content_block(item)]`
- **list/tuple 全部是 ContentBlock** → 直接返回
- **list/tuple 包含 ContentBlock/Image/Audio/File** → 逐项调用 `_convert_to_single_content_block()` 转换
- **list/tuple 不含上述类型** → 整个列表 JSON 序列化为单个 `TextContent`

`_convert_to_single_content_block()` 处理各类型：
- `ContentBlock` 直接返回
- `Image` → `item.to_image_content()`
- `Audio` → `item.to_audio_content()`
- `File` → `item.to_resource_content()`
- `str` → `TextContent(type="text", text=item)`
- 其他 → `TextContent(type="text", text=_serialize_with_fallback(item, serializer))`

## 5.5 `default_serializer` — 默认序列化器

`default_serializer`（定义于 `tool.py`）是全局默认的序列化函数：

```python
def default_serializer(data: Any) -> str:
    return pydantic_core.to_json(data, fallback=str).decode()
```

使用 `pydantic_core.to_json()` 序列化，`fallback=str` 确保任何无法序列化的对象都退化为 `str()` 表示。`_serialize_with_fallback()` 先尝试用户自定义 `serializer`，失败后回退到 `default_serializer`。

## 5.6 FunctionTool — 函数工具

### 5.6.1 类定义

`FunctionTool`（定义于 `function_tool.py`）继承 `Tool`，添加两个字段：

```python
class FunctionTool(Tool):
    fn: SkipJsonSchema[Callable[..., Any]]  # 经过 DI 处理后的可调用对象
    return_type: Annotated[SkipJsonSchema[Any], Field(exclude=True)] = None
```

`fn` 存储的是经过 `transform_context_annotations()` 处理但**尚未** `without_injected_parameters()` 包装的原始函数。包装在 `run()` 时动态进行。`return_type` 保存原始返回类型注解，供注册期逻辑（如 Prefab UI 返回类型推断）使用；运行时的结构化输出决策主要由 `output_schema` 和 `x-fastmcp-wrap-result` 控制。

### 5.6.2 `from_function()` — 核心工厂方法

`FunctionTool.from_function()` 接受原始函数和可选的 `ToolMeta` 配置。关键流程：

**1. 参数互斥检查**：`metadata` 和个别参数不能同时提供。

**2. 构建 ToolMeta**：如果没有提供 `metadata`，从个别参数构建。

**3. 弃用警告**：`serializer` 和 `exclude_args` 已弃用，发出 `DeprecationWarning`。

**4. 调用 ParsedFunction**：

```python
parsed_fn = ParsedFunction.from_function(fn, exclude_args=metadata.exclude_args)
```

这一步完成函数内省、DI 转换、输入/输出 Schema 生成。

**5. 函数名提取**：优先使用 `metadata.name`，其次 `parsed_fn.name`。Lambda 函数必须提供名称。

**6. TaskConfig 规范化**：

```python
if task_value is None:
    task_config = TaskConfig(mode="forbidden")
elif isinstance(task_value, bool):
    task_config = TaskConfig.from_bool(task_value)
else:
    task_config = task_value
task_config.validate_function(fn, func_name)
```

**7. output_schema 处理**：`NotSet` 使用自动生成的 schema，显式提供的 schema 必须通过 `_is_object_schema()` 验证为对象类型；显式提供的非对象 schema 会直接报错。只有自动推导得到的非对象返回类型才会通过 `_WrappedResult[T]` 自动包装。

**8. 构造实例**：最终构造 `FunctionTool`，`fn=parsed_fn.fn`（经过 DI 转换后的函数）。

下图展示了 `FunctionTool.from_function()` 如何合并 metadata、task 和 output schema 的决策过程：

![D05_07 工厂决策](../diagrams/D05_07_function_tool_factory_decisions.svg)

### 5.6.3 `run()` — 执行逻辑

`FunctionTool.run()` 是工具执行的核心：

```python
async def run(self, arguments: dict[str, Any]) -> ToolResult:
    wrapper_fn = without_injected_parameters(self.fn)
    type_adapter = get_cached_typeadapter(wrapper_fn)

    if self.timeout is not None:
        try:
            with anyio.fail_after(self.timeout):
                if is_coroutine_function(wrapper_fn):
                    result = await type_adapter.validate_python(arguments)
                else:
                    result = await call_sync_fn_in_threadpool(
                        type_adapter.validate_python, arguments
                    )
                    if inspect.isawaitable(result):
                        result = await result
        except TimeoutError:
            raise McpError(ErrorData(
                code=-32000,
                message=f"Tool '{self.name}' execution timed out after {self.timeout}s",
            )) from None
    else:
        # 无超时的相同执行路径
        ...

    return self.convert_result(result)
```

关键设计决策：

1. **`without_injected_parameters(self.fn)` 在每次调用时执行**：这个包装函数会在内部解析 DI 依赖（Context、Docket 等），确保每次调用获得正确的请求上下文。

2. **`get_cached_typeadapter(wrapper_fn)`**：FastMCP 在这里使用 Pydantic `TypeAdapter` 对可调用对象做参数适配。源码可直接证明的是它调用了 `validate_python(arguments)`；其内部如何执行可调用对象属于 Pydantic 的实现细节。`get_cached_typeadapter()` 使用 `@lru_cache(maxsize=5000)` 缓存 `TypeAdapter` 实例，避免重复创建的开销。它还会将 `Annotated[Type, "description"]` 转换为 `Annotated[Type, Field(description="description")]`。

3. **超时处理**：`anyio.fail_after(self.timeout)` 创建一个取消作用域（cancel scope），超时触发 `TimeoutError`，被捕获后转换为 MCP 错误码 `-32000` 的 `McpError`。

4. **同步函数处理**：`call_sync_fn_in_threadpool()` 将同步函数放入线程池执行，避免阻塞事件循环。返回结果如果是 `awaitable`（例如 `partial(async_fn)` 的返回），再进行一次 `await`。

下图展示了工具执行的高层时序（`call_tool` → `_run` → `run`）：

![D05_03 执行时序](../diagrams/D05_03_tool_execution_sequence.svg)

## 5.7 独立装饰器 `@tool`

### 5.7.1 调用模式

`@tool` 装饰器（定义于 `function_tool.py`）支持四种常见写法：

```python
@tool                        # 无参——fn 通过 name_or_fn 传入
@tool()                      # 空括号——等价于 name_or_fn=None 的默认装饰器形式
@tool("custom_name")         # 字符串参数——指定工具名
@tool(name="x", timeout=30)  # 关键字参数——完整配置
```

其中三个 `@overload` 负责覆盖“直接传入函数”“传入字符串名称”“`name_or_fn=None` 的关键字/空括号形式”这三类分派路径。

### 5.7.2 装饰器模式

装饰器行为由 `fastmcp.settings.decorator_mode` 控制：

**`"function"` 模式（默认）**：调用 `attach_metadata()`，创建 `ToolMeta` 冻结数据类并附加到 `fn.__fastmcp__`（对于具有 `__func__` 属性的可调用对象如 staticmethod，则附加到 `fn.__func__.__fastmcp__`），返回**原始函数不变**。这是惰性设计——工具的实际创建延迟到 `server.add_tool()` 调用时。

```python
def attach_metadata(fn: F, tool_name: str | None) -> F:
    metadata = ToolMeta(name=tool_name, version=version, ...)
    target = fn.__func__ if hasattr(fn, "__func__") else fn
    target.__fastmcp__ = metadata
    return fn
```

**`"object"` 模式（已弃用）**：调用 `create_tool()`，直接创建 `FunctionTool` 对象并返回（替代原始函数）。发出 `DeprecationWarning`。

### 5.7.3 ToolMeta 数据类

`ToolMeta`（定义于 `function_tool.py`）是冻结的 `dataclass`，存储所有装饰器参数：

```python
@dataclass(frozen=True, kw_only=True)
class ToolMeta:
    type: Literal["tool"] = field(default="tool", init=False)  # 类型标识，不可设置
    name: str | None = None
    version: str | int | None = None
    title: str | None = None
    description: str | None = None
    icons: list[Icon] | None = None
    tags: set[str] | None = None
    output_schema: dict[str, Any] | NotSetT | None = NotSet
    annotations: ToolAnnotations | None = None
    meta: dict[str, Any] | None = None
    app: Any = None                    # MCP Apps 配置
    task: bool | TaskConfig | None = None
    exclude_args: list[str] | None = None  # 已弃用
    serializer: Any | None = None          # 已弃用
    timeout: float | None = None
    auth: AuthCheck | list[AuthCheck] | None = None
    enabled: bool = True
```

`type` 字段 `init=False` 确保总是 `"tool"`，用于运行时区分 `ToolMeta` 和 `ResourceMeta` 等其他元数据类型。`output_schema` 使用 `NotSet` 哨兵值区分"未设置"和"显式设为 None"——`NotSet` 表示使用自动推导的 schema，`None` 表示不生成输出 schema。

### 5.7.4 classmethod 装饰器顺序

`@tool` 在检测到 `name_or_fn` 是 `classmethod` 时抛出 `TypeError`，提示用户必须将 `@classmethod` 放在 `@tool` 上方。

## 5.8 Tool.from_tool() → TransformedTool

`Tool.from_tool()` 创建变换工具。它先调用 `_ensure_tool()` 将可调用对象归一化为 `Tool`，然后委托给 `TransformedTool.from_tool()`：

```python
@classmethod
def from_tool(cls, tool, *, name=None, transform_args=None, transform_fn=None, ...):
    from fastmcp.tools.tool_transform import TransformedTool
    tool = cls._ensure_tool(tool)
    return TransformedTool.from_tool(tool=tool, transform_fn=transform_fn, ...)
```

`TransformedTool`（定义于 `tool_transform.py`）持有 `parent_tool`（原始工具引用）和 `transform_args: dict[str, ArgTransform]`（参数变换配置）。`ArgTransform` 数据类支持 `name`（重命名）、`description`（描述修改）、`default`/`default_factory`（默认值注入）、`type`（类型更改）、`hide`（隐藏参数）、`required`（强制必需）等变换操作。

执行时，`TransformedTool.run()` 将 `_current_tool` 上下文变量设为自身，使得自定义 `transform_fn` 内部可以调用 `forward(**kwargs)` 和 `forward_raw(**kwargs)` 将请求转发给父工具。

## 5.9 ParsedFunction — 函数解析引擎

`ParsedFunction`（定义于 `function_parsing.py`）是函数内省的核心数据结构：

```python
@dataclass
class ParsedFunction:
    fn: Callable[..., Any]        # 经过 DI 转换后的函数
    name: str                      # 函数名
    description: str | None        # 文档字符串
    input_schema: dict[str, Any]   # 输入参数 JSON Schema
    output_schema: dict[str, Any] | None  # 输出 JSON Schema
    return_type: Any = None        # 原始返回类型注解
```

`ParsedFunction.from_function()` 的完整流程：

**1. 签名验证**：拒绝 `*args` 和 `**kwargs`，验证 `exclude_args` 中的参数存在且有默认值。

**2. 名称和文档提取**：`fn_name = getattr(fn, "__name__", None) or fn.__class__.__name__`，`fn_doc = inspect.getdoc(fn)`。

**3. 可调用类和 staticmethod 处理**：非常规函数提取 `__call__` 方法，`staticmethod` 提取 `__func__`。

**4. 依赖注入转换**：
```python
fn = transform_context_annotations(fn)     # Context 类型 → CurrentContext()/OptionalCurrentContext() 默认值
wrapper_fn = without_injected_parameters(fn)  # 创建无 DI 参数的包装函数
```

**5. 排除参数处理**：如果有 `exclude_args`，调用 `create_function_without_params()` 从签名中移除指定参数。

**6. 输入 Schema 生成**：
```python
input_type_adapter = get_cached_typeadapter(wrapper_fn)
input_schema = input_type_adapter.json_schema()
input_schema = compress_schema(input_schema, prune_params=prune_params, prune_titles=True)
```

**7. 输出 Schema 生成**：返回类型经过 `replace_type()` 替换不可序列化类型（`Image`、`Audio`、`File`、`ToolResult`、MCP 内容类型、Prefab 类型）为 `_UnserializableType`。然后尝试生成 Schema，如果抛出 `PydanticSchemaGenerationError`，异常消息中包含 `_UnserializableType` 时完全静默，不包含时仅记录 debug 日志；两种情况都不会抛出异常，`output_schema` 保持为 `None`。

对于能生成 Schema 但结果非对象类型的情况，使用 `_WrappedResult[T]` 泛型包装：
```python
if not _is_object_schema(base_schema):
    wrapped_type = _WrappedResult[clean_output_type]
    output_schema = get_cached_typeadapter(wrapped_type).json_schema(mode="serialization")
    output_schema["x-fastmcp-wrap-result"] = True
```

`_is_object_schema()` 递归检查 JSON Schema 是否代表对象类型，支持 `$ref` 引用解析（RFC 6901 JSON Pointer 遍历）。

注意：这里的自动包装只适用于框架根据返回类型推导 `output_schema` 的路径；如果用户显式传入非对象 `output_schema`，`FunctionTool.from_function()` 会先拒绝。

下图展示了 `ParsedFunction.from_function()` 的内部步骤：

![D05_04 from_function 内部](../diagrams/D05_04_from_function_internals.svg)

## 5.10 小结

工具系统的数据流路径为：用户函数 → `@tool` 装饰器附加 `ToolMeta`，或 `@server.tool` 直接委托给本地 provider → 需要归一化时通过 `_ensure_tool()` / `FunctionTool.from_function()` → `ParsedFunction.from_function()` 完成签名解析和 Schema 生成 → 构造 `FunctionTool` 并存入 `LocalProvider` 的统一 `_components` 存储 → 客户端调用时通过 `_run()` → `run()` → 调用 `TypeAdapter.validate_python()` 做参数适配 → `convert_result()` 生成 `ToolResult` → `to_mcp_result()` 返回协议响应。整个设计体现了“约定优于配置”——大多数情况下用户只需写普通 Python 函数并通过装饰器或注册方法接入。

下图展示了 FastMCP.call_tool() 的服务端执行路径，包括回退与异常翻译：

![D05_08 server.call_tool 路径](../diagrams/D05_08_server_call_tool_path.svg)
