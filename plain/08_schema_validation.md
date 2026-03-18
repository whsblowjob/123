# 第八章：Schema 生成与验证管线（Schema Generation & Validation Pipeline）

## 8.1 概述

Schema 生成和验证是 FastMCP 将 Python 类型系统映射到 MCP 协议 JSON Schema 的核心管线。这套机制深度依赖 Pydantic v2 的 `TypeAdapter`，通过函数签名内省自动生成输入/输出 Schema，并经过一系列优化步骤使其符合 MCP 客户端的期望。本章深入分析 `ParsedFunction`（`tools/function_parsing.py`）的完整 Schema 生成路径、`compress_schema()`（`utilities/json_schema.py`）的 Schema 压缩算法、`get_cached_typeadapter()`（`utilities/types.py`）的 TypeAdapter 缓存机制、以及 `without_injected_parameters()`（`server/dependencies.py`）的 DI 参数剥离。

## 8.2 ParsedFunction：核心 Schema 生成管道

`ParsedFunction`（定义于 `tools/function_parsing.py`）是一个 `@dataclass`，持有函数、名称、描述、输入 Schema、输出 Schema 和返回类型。它的 `from_function()` 类方法是整个框架中最关键的函数内省路径。

下图展示了 `from_function()` 从签名检查到 Schema 输出的完整管线：

![D08_01 Schema 生成管线](../diagrams/D08_01_schema_generation_pipeline.svg)

### 8.2.1 from_function() 完整流程

**步骤 1：签名检查**

```python
if validate:
    sig = inspect.signature(fn)
    for param in sig.parameters.values():
        if param.kind == inspect.Parameter.VAR_POSITIONAL:
            raise ValueError("Functions with *args are not supported as tools")
        if param.kind == inspect.Parameter.VAR_KEYWORD:
            raise ValueError("Functions with **kwargs are not supported as tools")
```

同时验证 `exclude_args` 中的参数必须存在于函数签名中且有默认值。`validate=False` 可跳过此检查。

**步骤 2：处理 callable class / staticmethod**

```python
fn_name = getattr(fn, "__name__", None) or fn.__class__.__name__
fn_doc = inspect.getdoc(fn)

# 可调用类 → __call__ 方法
if not inspect.isroutine(fn) and not isinstance(fn, functools.partial):
    fn = fn.__call__
# staticmethod → 底层函数
if isinstance(fn, staticmethod):
    fn = fn.__func__
```

名称和文档字符串在修改 `fn` 之前提取，确保使用原始对象的信息。

**步骤 3：transform_context_annotations()**

```python
fn = transform_context_annotations(fn)
```

该函数（定义于 `server/dependencies.py`）扫描函数签名中所有类型注解为 `Context` 的参数，将其默认值替换为 `CurrentContext()`（或 `OptionalCurrentContext()` 当默认值为 `None` 时）。这是一个 `Dependency` 子类，将 Context 注入统一到 `uncalled_for` DI 框架。

实现细节：
- 使用 `get_type_hints(fn, include_extras=True)` 获取解析后的类型注解
- 通过 `is_class_member_of_type(annotation, Context)` 检查，支持 `Union` 和 `Annotated` 类型中的 Context
- 如果参数已有 `Dependency` 类型的默认值，跳过（用户显式配置的优先）
- 修改签名后需要重排 `POSITIONAL_OR_KEYWORD` 参数：无默认值的参数必须在有默认值的参数之前
- 调用 `_clear_signature_caches(fn)` 清除 `uncalled_for` 的签名缓存

**步骤 4：without_injected_parameters()**

```python
wrapper_fn = without_injected_parameters(fn)
```

该函数（定义于 `server/dependencies.py`，`@lru_cache(maxsize=5000)` 缓存）创建一个新的 async 包装函数，其签名中不包含任何 DI 参数：

```python
def without_injected_parameters(fn):
    context_kwarg = find_kwarg_by_type(fn, Context)
    dependency_params = get_dependency_parameters(fn)

    exclude = set()
    if context_kwarg:
        exclude.add(context_kwarg)
    if dependency_params:
        exclude.update(dependency_params.keys())

    if not exclude:
        return fn  # 无 DI 参数，返回原函数

    # 构建仅包含用户参数的新签名
    sig = inspect.signature(fn)
    user_params = [p for n, p in sig.parameters.items() if n not in exclude]
    new_sig = inspect.Signature(user_params)

    async def wrapper(**user_kwargs):
        async with resolve_dependencies(fn, user_kwargs) as resolved_kwargs:
            if fn_is_async:
                return await fn(**resolved_kwargs)
            else:
                result = await call_sync_fn_in_threadpool(fn, **resolved_kwargs)
                if inspect.isawaitable(result):
                    result = await result
                return result

    wrapper.__signature__ = new_sig
    wrapper.__annotations__ = {k: v for k, v in resolved_hints.items()
                                if k not in exclude and k != "return"}
    return wrapper
```

关键特性：
- 包装函数始终是 async 的，即使原函数是同步的
- 运行时通过 `resolve_dependencies()` 自动解析 DI 参数
- `resolve_dependencies()` 先过滤掉用户参数中与 DI 参数同名的键（安全措施），再通过 `_resolve_fastmcp_dependencies()` 解析依赖
- 使用 `get_type_hints(fn, include_extras=True)` 解析原函数的注解，避免包装函数的 `__globals__` 指向 `dependencies.py` 导致的前向引用解析失败

**步骤 5：create_function_without_params()（如有 exclude_args）**

```python
if exclude_args:
    wrapper_fn = create_function_without_params(wrapper_fn, list(exclude_args))
```

通过创建新的 `types.FunctionType` 对象，从 `__annotations__` 和 `__signature__` 中移除指定参数。这处理用户通过 `exclude_args` 手动排除的参数。

**步骤 6：get_cached_typeadapter(wrapper_fn)**

```python
input_type_adapter = get_cached_typeadapter(wrapper_fn)
```

该函数（定义于 `utilities/types.py`，`@lru_cache(maxsize=5000)` 缓存）为函数创建 Pydantic `TypeAdapter`。对于函数类型，TypeAdapter 将函数签名解析为等效的 Pydantic 模型。

特殊处理：如果函数的注解中包含 `Annotated[Type, "string"]` 模式（裸字符串作为元数据），自动转换为 `Annotated[Type, Field(description="string")]`。这需要创建新的 `types.FunctionType` 对象以修改 `__annotations__`。

缓存使用函数对象本身作为键（通过 `lru_cache` 的默认 hash/eq）。

**步骤 7：json_schema() 生成输入 Schema**

```python
input_schema = input_type_adapter.json_schema()
```

Pydantic TypeAdapter 生成的 JSON Schema 通常包含：`$defs`（共享类型定义）、`title`（自动生成的类名/字段名）、`additionalProperties: false`（严格模式）、根级 `$ref`（自引用类型）。

**步骤 8：compress_schema() 压缩**

```python
input_schema = compress_schema(input_schema, prune_params=prune_params, prune_titles=True)
```

详见 8.3 节。

**步骤 9：输出 Schema 生成**

输出 Schema 的生成路径更加复杂，需要处理多种不可序列化类型和 MCP 的对象类型要求。

**9a. 获取返回类型**

```python
sig = inspect.signature(fn)  # 注意：使用原始 fn，不是 wrapper_fn
output_type = sig.return_annotation

# 处理 from __future__ import annotations 的字符串注解
if isinstance(output_type, str):
    type_hints = get_type_hints(fn, include_extras=True)
    output_type = type_hints.get("return", output_type)
```

**9b. 替换不可序列化类型**

```python
# Prefab 子类需要特殊处理（replace_type 只做精确匹配）
if _PREFAB_TYPES and _contains_prefab_type(output_type):
    output_type = _UnserializableType

# 精确匹配替换
clean_output_type = replace_type(
    output_type,
    dict.fromkeys(
        (Image, Audio, File, ToolResult,
         mcp.types.TextContent, mcp.types.ImageContent,
         mcp.types.AudioContent, mcp.types.ResourceLink,
         mcp.types.EmbeddedResource, *_PREFAB_TYPES),
        _UnserializableType,
    ),
)
```

`_UnserializableType` 是一个空类（`class _UnserializableType: pass`），Pydantic 无法为其生成 Schema。`replace_type()` 递归遍历类型树（`Union`、`Annotated`、泛型参数），将指定类型替换为 `_UnserializableType`。

`_contains_prefab_type()` 处理 Prefab UI 类型的子类检查，因为 `replace_type()` 只做精确匹配，而 `Column`、`Card` 等 Prefab 子类需要通过 `issubclass` 检查。

替换目的：Image、Audio、File、ToolResult 等表示非结构化 MCP 内容，不应出现在结构化输出 Schema 中。如果函数返回 `Image | dict`，替换后会先变为 `_UnserializableType | dict`，然后再尝试生成 Schema；如果 Pydantic 无法为替换后的类型生成 Schema，`output_schema` 可能退化为 `None`。

下图展示了 `replace_type()` 如何递归遍历类型树并过滤不可序列化类型：

![D08_06 类型替换过滤](../diagrams/D08_06_replace_type_filtering.svg)

**9c. 非对象 Schema 包装**

```python
type_adapter = get_cached_typeadapter(clean_output_type)
base_schema = type_adapter.json_schema(mode="serialization")
```

注意使用 `mode="serialization"` 而非默认的 `"validation"` 模式，生成的 Schema 描述对象序列化后的形状。

MCP 协议要求 `outputSchema` 的根级类型必须是 `object`。`_is_object_schema()` 检查 Schema 是否满足：

```python
def _is_object_schema(schema, *, _root_schema=None, _seen_refs=None):
    if schema.get("type") == "object": return True
    if "properties" in schema: return True

    # 解析 $ref：按 JSON Pointer 路径（RFC 6901）遍历
    ref = schema.get("$ref")
    if not isinstance(ref, str) or not ref.startswith("#/"):
        return False
    # 解转义：~1 → /，~0 → ~
    # 递归检查目标 Schema，使用 _seen_refs 防止循环
```

对于非对象 Schema（`int`、`str`、`list` 等），使用 `_WrappedResult[T]` 泛型包装：

```python
@dataclass
class _WrappedResult(Generic[T]):
    result: T

if not _is_object_schema(base_schema):
    wrapped_type = _WrappedResult[clean_output_type]
    wrapped_adapter = get_cached_typeadapter(wrapped_type)
    output_schema = wrapped_adapter.json_schema(mode="serialization")
    output_schema["x-fastmcp-wrap-result"] = True
```

生成的 Schema 形如 `{"type": "object", "properties": {"result": {...}}, "required": ["result"]}`。`x-fastmcp-wrap-result` 扩展属性告诉运行时 `convert_result()` 将序列化后的 `structured` 包装为 `{"result": structured}`。

**9d. 异常处理**

```python
except PydanticSchemaGenerationError as e:
    if "_UnserializableType" not in str(e):
        logger.debug(f"Unable to generate schema for type {output_type!r}")
```

如果异常消息包含 `_UnserializableType`，说明返回类型完全由不可序列化类型组成（如纯 `Image`），这是预期行为，`output_schema` 保持 `None`。

### 8.2.2 _is_object_schema() 的 $ref 解析

该函数支持通过 `$ref` 引用解析来检查引用目标是否为对象类型：

```python
def _is_object_schema(schema, *, _root_schema=None, _seen_refs=None):
    root_schema = _root_schema or schema
    seen_refs = _seen_refs or set()

    # 直接检查
    if schema.get("type") == "object": return True
    if "properties" in schema: return True

    # $ref 解析
    ref = schema.get("$ref")
    if not isinstance(ref, str) or not ref.startswith("#/"):
        return False
    if ref in seen_refs:  # 防止循环
        return False

    # 按 JSON Pointer (RFC 6901) 遍历路径
    pointer = ref.removeprefix("#/")
    segments = pointer.split("/")
    target = root_schema
    for segment in segments:
        unescaped = segment.replace("~1", "/").replace("~0", "~")
        target = target[unescaped]

    return _is_object_schema(target, _root_schema=root_schema,
                              _seen_refs=seen_refs | {ref})
```

## 8.3 compress_schema()：Schema 压缩管线

`compress_schema()`（定义于 `utilities/json_schema.py`）是 Schema 后处理的统一入口，其整体流程如下图所示：

![D08_02 compress_schema 流程](../diagrams/D08_02_compress_schema_flow.svg)

```python
def compress_schema(
    schema, prune_params=None, prune_additional_properties=False,
    prune_titles=False, dereference=False,
) -> dict[str, Any]:
```

### 8.3.1 处理步骤

下图展示了 `compress_schema()` 内部各处理阶段的详细逻辑：

![D08_04 compress_schema 内部](../diagrams/D08_04_compress_schema_internals.svg)

**1. 可选的解引用**（`dereference=True` 时）

`dereference_refs(schema)` 将所有 `$ref` 引用内联为实际定义：

- 先调用 `_defs_have_cycles()` 检测循环引用（DFS 三状态着色：UNVISITED=0、IN_STACK=1、DONE=2）
- 有循环 → 回退到 `resolve_root_ref()` 仅解析根级引用
- 无循环 → `jsonref.replace_refs(schema, proxies=False, lazy_load=False)` 全量内联
- 内联后调用 `_merge_ref_siblings()` 恢复丢失的兄弟关键字（`description`、`default`、`examples`）
- 移除 `$defs`

解引用默认开启（`FastMCP(dereference_schemas=True)`），由中间件层的 `DereferenceRefsMiddleware` 处理。当前默认覆盖 `tools/list` 和 `resources/templates/list` 返回的 schema。

下图展示了 `dereference_refs()` 的循环检测与内联流程：

![D08_05 解引用流程](../diagrams/D08_05_dereference_refs_flow.svg)

**2. 根级 $ref 解析**

```python
schema = resolve_root_ref(schema)
```

始终执行。处理 Pydantic 为自引用模型生成的 `{"$ref": "#/$defs/Node", "$defs": {...}}`。触发条件：根级有 `$ref` + `$defs` + 无 `type`。解析方法：将引用的定义内联到根级，保留 `$defs` 供嵌套引用使用。

**3. 参数裁剪**

```python
for param in prune_params or []:
    schema = _prune_param(schema, param=param)
```

`_prune_param()` 从 `properties` 和 `required` 中移除指定参数。保留空的 `properties` 对象（不移除）。

**4. 单遍优化**

```python
schema = _single_pass_optimize(schema, prune_titles=prune_titles,
                                prune_additional_properties=prune_additional_properties,
                                prune_defs=True)
```

`_single_pass_optimize()` 在一次树遍历中执行三个操作：

**Phase 1**：遍历主 Schema（跳过 `$defs` 部分）
- 收集所有 `$ref` 引用到 `root_refs` 集合
- 移除 Schema 元数据中的 `title`（仅当节点包含 `type`、`properties`、`$ref`、`items`、`allOf`/`oneOf`/`anyOf`、`required` 等 Schema 关键字时，避免误删数据字段）
- 可选移除 `additionalProperties: false`（默认保留，Claude 等客户端要求）

**Phase 2**：遍历 `$defs` 中的每个定义，构建 `def_dependencies` 邻接表

**Phase 3**：可达性分析
- `is_def_used(def_name)` 递归检查定义是否从 `root_refs` 可达
- 使用 `visiting` 集合防止循环引用导致无限递归
- 移除所有不可达定义，清理空的 `$defs`

深度限制：`depth > 50` 时停止递归，防止异常深层嵌套导致栈溢出。

下图展示了 `_single_pass_optimize()` 的三阶段处理流程：

![D08_07 单遍清理](../diagrams/D08_07_single_pass_schema_cleanup.svg)

### 8.3.2 _merge_ref_siblings() 兄弟关键字合并

`jsonref.replace_refs()` 在解引用时会丢失 `$ref` 旁的兄弟关键字。Pydantic 常在 `$ref` 旁放置 `description`、`default`、`examples` 等：

```json
{"$ref": "#/$defs/Category", "default": "a", "description": "分类"}
```

解引用后变为 `{"enum": ["a", "b"], "type": "string"}`，丢失了 `default` 和 `description`。

`_merge_ref_siblings()` 并行遍历原始和解引用后的 Schema 树，将丢失的兄弟合并回来。使用 `visited` 集合防止循环引用导致无限递归。

## 8.4 get_cached_typeadapter()：TypeAdapter 缓存

`get_cached_typeadapter()`（定义于 `utilities/types.py`）使用 `@lru_cache(maxsize=5000)` 缓存 TypeAdapter 实例。

对于函数/方法类型，执行额外的注解处理：

1. `get_type_hints(cls, include_extras=True)` 解析前向引用
2. 检测 `Annotated[Type, "string"]` 模式（裸字符串作为第二个 Annotated 参数），转换为 `Annotated[Type, Field(description="string")]`
3. 如果注解被修改，创建新的 `types.FunctionType` 对象，复制 `__code__`、`__globals__`、`__defaults__`、`__closure__` 等，设置新的 `__annotations__` 和 `__kwdefaults__`
4. 支持 bound method：通过 `types.MethodType(new_func, cls.__self__)` 保持绑定关系

缓存确保相同的函数只创建一次 TypeAdapter，避免重复的签名解析开销。

## 8.5 without_injected_parameters()：DI 参数剥离

该函数（定义于 `server/dependencies.py`）是 Schema 生成的关键预处理步骤：

```python
@lru_cache(maxsize=5000)
def without_injected_parameters(fn):
    context_kwarg = find_kwarg_by_type(fn, Context)
    dependency_params = get_dependency_parameters(fn)

    exclude = set()
    if context_kwarg: exclude.add(context_kwarg)
    if dependency_params: exclude.update(dependency_params.keys())

    if not exclude: return fn
```

识别两类 DI 参数：
- `find_kwarg_by_type(fn, Context)`：通过类型注解识别 Context 参数（支持 `Union`、`Annotated`）
- `get_dependency_parameters(fn)`：通过 `uncalled_for` 库识别所有 `Dependency` 默认值参数，包括 `Depends()`、`CurrentContext()` 等

返回的包装函数：
- 签名中只包含用户参数
- `__annotations__` 过滤掉 DI 参数和 `return`
- 运行时通过 `resolve_dependencies()` 异步上下文管理器解析 DI 参数
- 同步函数通过 `call_sync_fn_in_threadpool()` 在线程池中执行

## 8.6 验证时执行

FastMCP 在这里调用 `TypeAdapter.validate_python(arguments)` 对参数做适配。至于它在 Pydantic 内部如何执行，属于 Pydantic 的实现细节，不应仅凭 FastMCP 源码展开为更具体的内部流程：

```python
# FunctionTool.run() 中
wrapper_fn = without_injected_parameters(self.fn)
type_adapter = get_cached_typeadapter(wrapper_fn)
result = await type_adapter.validate_python(arguments)  # 参数适配

# FunctionPrompt.render() 中
type_adapter = get_cached_typeadapter(self.fn)
result = await type_adapter.validate_python(kwargs)      # 参数适配
```

从 FastMCP 源码能直接确认的是：
1. `FunctionTool.run()` 和 `FunctionPrompt.render()` 都会把参数字典交给 `TypeAdapter.validate_python(...)`
2. 该调用的返回值会被 FastMCP 当作后续执行/结果转换链路的输入继续处理
3. 更细的“Pydantic 如何展开参数、何时应用默认值、如何调用可调用对象”等行为，属于 Pydantic 自身实现细节，不应仅凭本仓库源码写成确定事实

这个设计避免了手动将参数字典解包为函数调用的样板代码。

## 8.7 output_schema 规则与 ToolResult 的 structured_content

下图展示了输出 Schema 从类型判断到 `structured_content` 生成的完整决策路径：

![D08_03 输出 Schema 决策](../diagrams/D08_03_output_schema_decision.svg)

### 8.7.1 MCP 的 object 类型要求

MCP 协议要求 `outputSchema` 的根级类型必须是 `object`。对于返回 `int`、`str`、`list` 等非对象类型的工具，FastMCP 使用 `_WrappedResult[T]` 自动包装：

```python
# 函数返回 int → Schema 变为：
{
    "type": "object",
    "properties": {"result": {"type": "integer"}},
    "required": ["result"],
    "x-fastmcp-wrap-result": true
}
```

这条自动包装路径只适用于框架根据返回类型推导 `output_schema` 的情况；如果用户显式传入非对象 `output_schema`，`FunctionTool.from_function()` 会先用 `_is_object_schema()` 拒绝。

### 8.7.2 convert_result() 中的 structured_content 处理

`Tool.convert_result()` 根据 `output_schema` 的存在和 `x-fastmcp-wrap-result` 标记决定 `structured_content` 的值：

```python
def convert_result(self, raw_value):
    content = _convert_to_content(raw_value, serializer=self.serializer)

    # ContentBlock / Image / Audio / File 类型（或含 ContentBlock 的列表）且无 output_schema：跳过 structured_content
    if self.output_schema is None and (
        isinstance(raw_value, ContentBlock | Audio | Image | File)
        or (isinstance(raw_value, list | tuple) and any(isinstance(item, ContentBlock) for item in raw_value))
    ):
        return ToolResult(content=content)

    try:
        structured = pydantic_core.to_jsonable_python(raw_value)
    except pydantic_core.PydanticSerializationError:
        return ToolResult(content=content)  # 无法序列化时降级为仅 content

    if self.output_schema is None:
        # 无 Schema：仅 dict 类型设置 structured_content
        if isinstance(structured, dict):
            return ToolResult(content=content, structured_content=structured)
        return ToolResult(content=content)

    # 有 Schema：检查 wrap 标记
    wrap_result = self.output_schema.get("x-fastmcp-wrap-result")
    return ToolResult(
        content=content,
        structured_content={"result": structured} if wrap_result else structured,
    )
```

决策逻辑：
| output_schema | x-fastmcp-wrap-result | 原始值 | structured_content |
|:---:|:---:|:---:|:---:|
| `None` | — | `dict` | 原始值 |
| `None` | — | 非 dict | `None` |
| 存在 | `False` / 无 | 任意 | 原始序列化值 |
| 存在 | `True` | 任意 | `{"result": 原始序列化值}` |

### 8.7.3 ToolResult 的 structured_content 验证

`ToolResult.__init__()` 要求 `structured_content` 在序列化后必须是 `dict` 类型。非 dict 会抛出 `ValueError`。这确保了与 MCP 协议的对象类型要求一致。

序列化过程使用 `pydantic_core.to_jsonable_python(value=structured_content)`，Prefab 类型在此之前转换为 JSON 格式。

### 8.7.4 ToolResult.to_mcp_result() 的输出形式

```python
def to_mcp_result(self):
    if self.meta is not None:
        return CallToolResult(structuredContent=..., content=..., _meta=...)
    if self.structured_content is None:
        return self.content                      # list[ContentBlock]
    return self.content, self.structured_content  # tuple
```

返回 `tuple` 时，`ToolResult.to_mcp_result()` 会直接把该二元组返回给 MCP 适配层；在后台任务的 `tasks_result_handler()` 路径中，FastMCP 才会显式组装 `CallToolResult(content=..., structuredContent=...)`。

## 8.8 Schema 生成在不同组件中的应用

| 组件 | 输入 Schema 路径 | 输出 Schema | Schema 压缩选项 |
|------|-----------------|-------------|----------------|
| `FunctionTool` | `ParsedFunction.from_function()` | `ParsedFunction.output_schema` | `prune_titles=True` |
| `FunctionResourceTemplate` | `TypeAdapter(wrapper_fn).json_schema()` + `compress_schema()` | 无 | `prune_titles=True` |
| `FunctionPrompt` | `TypeAdapter(wrapped_fn).json_schema()` → 转换为 `PromptArgument` 列表 | 无 | `prune_titles=True` |

`FunctionPrompt` 不直接使用 JSON Schema 作为参数定义。MCP 协议的 Prompt 接口使用 `PromptArgument`（name + description + required）而非 JSON Schema。`FunctionPrompt.from_function()` 将 Schema 的 `properties` 映射为 `PromptArgument` 列表，并在 `description` 中注入非字符串参数的 JSON Schema 信息。

只有 `FunctionTool` 使用完整的 `ParsedFunction`（包含输入和输出 Schema）。`FunctionResourceTemplate` 和 `FunctionPrompt` 直接使用底层的 `get_cached_typeadapter()` + `compress_schema()` 组合。

## 8.9 小结

FastMCP 的 Schema 管线以 `ParsedFunction.from_function()` 为核心，实现了从 Python 类型注解到 MCP JSON Schema 的完整转换。预处理阶段通过 `transform_context_annotations()` 和 `without_injected_parameters()` 统一了 DI 处理。`compress_schema()` 通过根级 $ref 解析、参数裁剪和单遍优化确保 Schema 既符合 MCP 规范又对各种客户端兼容。输出 Schema 的特殊处理——不可序列化类型替换、非对象类型包装（`_WrappedResult`）、`x-fastmcp-wrap-result` 标记——形成了一条从类型注解到运行时 `structured_content` 包装的完整链路。整个体系的设计原则是：让用户只关注 Python 类型注解，框架自动处理所有 Schema 生成、压缩、验证和结果序列化细节。
