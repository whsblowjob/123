# 第七章：提示词系统（Prompt System）

## 7.1 概述

提示词系统是 FastMCP 三大核心子系统中最精简的一个。它将 Python 函数转化为 MCP 协议的提示词模板（`prompts/get`），支持参数化渲染、多消息对话构建和透明的字符串-到-类型转换。代码位于 `src/fastmcp/prompts/` 目录，包含两个模块：`prompt.py`（基类、消息类型、结果类型）和 `function_prompt.py`（函数提示词、装饰器、参数转换）。

提示词系统面临一个独特挑战：MCP 协议规定所有提示词参数都是**字符串类型**——`PromptArgument` 没有 `type` 或 `schema` 字段。`FunctionPrompt` 必须在运行时将这些字符串参数透明地转换为 Python 函数期望的实际类型。

下图展示了提示词系统的类层次结构，包括 `Prompt` 基类、`FunctionPrompt` 子类以及相关的数据类型之间的继承与组合关系：

![D07_01 Prompt 类层次](../diagrams/D07_01_prompt_class_hierarchy.svg)

## 7.2 核心类型

### 7.2.1 Message

`Message`（定义于 `prompts/prompt.py`）是提示词消息的原子单元，继承 `pydantic.BaseModel`：

```python
class Message(pydantic.BaseModel):
    role: Literal["user", "assistant"]
    content: TextContent | ImageContent | AudioContent | EmbeddedResource
```

构造函数 `__init__(self, content: Any, role="user")` 提供了自动序列化：

| 输入类型 | 转换行为 |
|---------|---------|
| `str` | `TextContent(type="text", text=content)` |
| `TextContent` / `ImageContent` / `AudioContent` / `EmbeddedResource` | 直接透传，不做任何转换 |
| 其他类型（`dict`、`list`、`BaseModel`） | `pydantic_core.to_json(content, fallback=str).decode()` → `TextContent` |

`fallback=str` 确保即使遇到无法序列化的对象也不会崩溃。默认角色为 `"user"`。

`to_mcp_prompt_message()` 将 `Message` 转换为 MCP 协议的 `PromptMessage(role=self.role, content=self.content)`。

### 7.2.2 PromptArgument

```python
class PromptArgument(FastMCPBaseModel):
    name: str                      # 参数名
    description: str | None = None  # 参数说明
    required: bool = False          # 是否必需
```

`PromptArgument` 是一个简单数据模型，表示提示词接受的参数。继承 `FastMCPBaseModel`（`extra="forbid"`）。注意它**没有** `type` 或 `schema` 字段——这是 MCP 协议层面的约束，不是 FastMCP 的选择。所有类型信息通过 `description` 字段间接传递（见 7.4.1）。

### 7.2.3 PromptResult

`PromptResult`（定义于 `prompts/prompt.py`）是提示词渲染的规范结果类型：

```python
class PromptResult(pydantic.BaseModel):
    messages: list[Message]
    description: str | None = None
    meta: dict[str, Any] | None = None
```

构造函数接受 `str | list[Message]`：

- `str` → `_normalize_messages()` 包装为 `[Message(str)]`
- `list[Message]` → 验证每项是 `Message` 实例，非 `Message` 抛出 `TypeError` 并附带 `Use Message(...) to wrap the value` 提示

`to_mcp_prompt_result()` 转换为 MCP 的 `GetPromptResult`：

```python
def to_mcp_prompt_result(self) -> GetPromptResult:
    mcp_messages = [m.to_mcp_prompt_message() for m in self.messages]
    return GetPromptResult(
        description=self.description,
        messages=mcp_messages,
        _meta=self.meta,  # Pydantic alias for meta field
    )
```

## 7.3 Prompt 基类

`Prompt`（定义于 `prompts/prompt.py`）继承 `FastMCPComponent`，核心字段：

```python
class Prompt(FastMCPComponent):
    KEY_PREFIX: ClassVar[str] = "prompt"

    arguments: list[PromptArgument] | None = None
    auth: SkipJsonSchema[AuthCheck | list[AuthCheck] | None] = None
```

`auth` 字段使用 `SkipJsonSchema` 和 `exclude=True`，不会出现在 JSON Schema 或序列化输出中。

### 7.3.1 render() 与 _render()

`render()` 是需子类覆盖的方法（raises `NotImplementedError`，未使用 `@abstractmethod`），子类必须实现。返回类型为 `str | list[Message | str] | PromptResult`。

`_render()` 是服务器调用的入口点，使用 `@overload` 定义两种签名：

- `_render(arguments, task_meta=None) → PromptResult`：同步执行
- `_render(arguments, task_meta=TaskMeta) → CreateTaskResult`：后台任务

实现逻辑：

```python
async def _render(self, arguments=None, task_meta=None):
    # 1. 检查是否需要后台任务执行
    task_result = await check_background_task(
        component=self, task_type="prompt",
        arguments=arguments, task_meta=task_meta,
    )
    if task_result:
        return task_result

    # 2. 同步执行
    result = await self.render(arguments)
    return self.convert_result(result)
```

这个设计允许任何 `Prompt` 子类通过设置 `task_config.mode` 支持后台执行，无需子类自行处理任务路由。

### 7.3.2 convert_result()

`Prompt.convert_result()` 统一处理三种返回值类型：

- **`PromptResult`** → 直接透传
- **`str`** → `PromptResult(raw_value, description=self.description, meta=self.meta)`
- **`list | tuple`** → 逐项处理：`Message` 直接使用，`str` 包装为 `Message(str)`，其他类型抛出 `TypeError`

关键细节：对于 `str` 和 `list` 分支，`convert_result()` 将组件自身的 `description` 和 `meta` 传播到 `PromptResult` 中。这确保渲染结果携带提示词级别的元数据。但如果用户返回 `PromptResult` 实例，则使用用户提供的值，不做覆盖。

### 7.3.3 to_mcp_prompt()

将 `Prompt` 转换为 MCP 协议的 `SDKPrompt`，支持 `**overrides` 参数覆盖任意字段：

```python
def to_mcp_prompt(self, **overrides) -> SDKPrompt:
    arguments = [
        SDKPromptArgument(name=arg.name, description=arg.description, required=arg.required)
        for arg in self.arguments or []
    ]
    return SDKPrompt(
        name=overrides.get("name", self.name),
        description=overrides.get("description", self.description),
        arguments=arguments,
        title=overrides.get("title", self.title),
        icons=overrides.get("icons", self.icons),
        _meta=overrides.get("_meta", self.get_meta()),
    )
```

## 7.4 FunctionPrompt

`FunctionPrompt`（定义于 `prompts/function_prompt.py`）继承 `Prompt`，持有 `fn: SkipJsonSchema[Callable[..., Any]]` 字段。

### 7.4.1 from_function() 创建流程

下图展示了 `FunctionPrompt.from_function()` 从接收原始函数到构建 `FunctionPrompt` 实例的完整注册流程：

![D07_04 注册流程](../diagrams/D07_04_prompt_from_function_registration.svg)

`FunctionPrompt.from_function()` 支持两种参数模式：传入 `PromptMeta` 对象（新方式）或传入独立关键字参数（向后兼容），两者互斥。

完整流程：

**1. 签名验证**

```python
sig = inspect.signature(fn)
for param in sig.parameters.values():
    if param.kind == inspect.Parameter.VAR_POSITIONAL:
        raise ValueError("Functions with *args are not supported as prompts")
    if param.kind == inspect.Parameter.VAR_KEYWORD:
        raise ValueError("Functions with **kwargs are not supported as prompts")
```

与 Tool 一致，禁止可变参数。对于 lambda，只有在未显式提供 `name` 时才会因 `func_name == "<lambda>"` 抛出 `ValueError`；显式命名后可以创建 Prompt。

**2. TaskConfig 规范化**

`task_value` → `TaskConfig.from_bool()` 或直接使用 → `task_config.validate_function(fn, func_name)` 验证函数兼容性。

**3. 可调用类 / staticmethod 处理**

```python
if not inspect.isroutine(fn) and not isinstance(fn, functools.partial):
    fn = fn.__call__
if isinstance(fn, staticmethod):
    fn = fn.__func__
```

**4. DI 转换**

```python
fn = transform_context_annotations(fn)    # Context → CurrentContext() DI 默认值
wrapped_fn = without_injected_parameters(fn)  # 剥离 DI 参数
```

**5. Schema 生成**

```python
type_adapter = get_cached_typeadapter(wrapped_fn)
parameters = type_adapter.json_schema()
parameters = compress_schema(parameters, prune_titles=True)
```

**6. PromptArgument 构建与非字符串参数的 Schema 附加**

遍历 Schema 的 `properties`，为每个参数创建 `PromptArgument`。对于类型注解不是 `str` 的参数，自动在描述中附加 JSON Schema 信息：

```python
if sig_param.annotation is not str:
    param_adapter = get_cached_typeadapter(sig_param.annotation)
    param_schema = param_adapter.json_schema()
    schema_str = json.dumps(param_schema, separators=(",", ":"))
    schema_note = f"Provide as a JSON string matching the following schema: {schema_str}"
    if arg_description:
        arg_description = f"{arg_description}\n\n{schema_note}"
    else:
        arg_description = schema_note
```

这个设计解决了 MCP 的字符串参数约束：客户端看到的参数描述中包含了期望的 JSON 格式信息。如果 `get_cached_typeadapter()` 失败（例如类型无法生成 Schema），`try/except` 静默处理，仅记录 debug 日志。

注意：Schema 描述注入时检查的是**原始签名** `sig.parameters`（而非包装后的签名），确保能访问到 DI 参数之外的所有原始注解。

**7. 构建 FunctionPrompt 实例**

最终的 `fn` 是经过 `without_injected_parameters()` 包装的版本，DI 参数在调用时自动解析。

### 7.4.2 _convert_string_arguments() 字符串参数转换

下图展示了字符串参数的两步转换策略（先 JSON 解析，再 Pydantic coercion 回退）的完整决策流程：

![D07_03 字符串转换](../diagrams/D07_03_prompt_string_conversion.svg)

MCP 协议要求所有提示词参数以字符串传递。`_convert_string_arguments()` 负责将这些字符串透明地转换为 Python 函数期望的类型：

```python
def _convert_string_arguments(self, kwargs):
    wrapper_fn = without_injected_parameters(self.fn)
    sig = inspect.signature(wrapper_fn)

    for param_name, param_value in kwargs.items():
        param = sig.parameters.get(param_name)
        if param is None:
            converted_kwargs[param_name] = param_value  # 不在签名中，原样传递
            continue

        # 情况 1：注解是 str 或值本身不是字符串 → 直接传递
        if param.annotation is str or param.annotation is inspect.Parameter.empty:
            converted_kwargs[param_name] = param_value
        elif not isinstance(param_value, str):
            converted_kwargs[param_name] = param_value

        # 情况 2：非字符串注解 + 字符串值 → 类型转换
        else:
            adapter = get_cached_typeadapter(param.annotation)
            try:
                # 先尝试 JSON 解析（适合复杂类型如 dict、list、Pydantic 模型）
                converted_kwargs[param_name] = adapter.validate_json(param_value)
            except (ValueError, TypeError, ValidationError):
                # 回退到 Python 验证（适合简单类型如 int("42")、bool("true")）
                converted_kwargs[param_name] = adapter.validate_python(param_value)
```

两步转换策略的设计理由：
- `validate_json("42")` 对 `int` 类型有效（JSON 解析 `42` 为整数）
- `validate_json('{"key":"val"}')` 对 `dict` 类型有效
- 但 `validate_json("hello")` 对 `str` 类型会失败（裸字符串不是有效 JSON）
- 回退到 `validate_python("42")` 可以处理 Pydantic 的 coercion

在 `_convert_string_arguments()` 这个辅助步骤内部，转换失败会先抛出包含参数名、原始值和期望类型细节的 `PromptError`；但在外层 `render()` 路径中，这个异常随后会被统一包装为通用的 `PromptError(f"Error rendering prompt {self.name}.")`，详细信息保留在异常链中而不会直接作为最终对外消息返回。

### 7.4.3 render() 执行流程

下图展示了 `render()` 方法从接收参数到返回 `PromptResult` 的完整时序，包括必需参数验证、字符串转换、TypeAdapter 调用和结果转换各阶段的交互：

![D07_02 渲染时序](../diagrams/D07_02_prompt_render_sequence.svg)

```python
async def render(self, arguments=None) -> PromptResult:
    # 1. 验证必需参数
    required = {arg.name for arg in self.arguments if arg.required}
    missing = required - set(arguments or {})
    if missing:
        raise ValueError(f"Missing required arguments: {missing}")

    # 2. 复制参数
    kwargs = arguments.copy() if arguments else {}

    # 3. 字符串参数类型转换（在 TypeAdapter 验证之前）
    kwargs = self._convert_string_arguments(kwargs)

    # 4. 过滤到有效参数（安全性：防止注入依赖参数覆盖）
    sig = inspect.signature(self.fn)
    valid_params = set(sig.parameters.keys())
    kwargs = {k: v for k, v in kwargs.items() if k in valid_params}

    # 5. 调用 TypeAdapter 做参数适配
    type_adapter = get_cached_typeadapter(self.fn)
    if is_coroutine_function(self.fn):
        result = await type_adapter.validate_python(kwargs)
    else:
        result = await call_sync_fn_in_threadpool(type_adapter.validate_python, kwargs)
        if inspect.isawaitable(result):
            result = await result

    # 6. 转换结果
    return self.convert_result(result)
```

关键设计决策：

- **步骤 3 在步骤 5 之前**：字符串转换必须在 TypeAdapter 验证之前完成，否则 Pydantic 会尝试将字符串直接验证为目标类型，可能导致意外的 coercion 行为
- **步骤 4 的安全过滤**：`self.fn` 已被 `without_injected_parameters()` 包装，其签名只包含用户参数。过滤确保外部调用者无法通过传递参数名来覆盖内部依赖注入参数
- **步骤 5 的 validate_python**：FastMCP 在这里调用 `TypeAdapter.validate_python(kwargs)` 做参数适配。其内部如何执行可调用对象属于 Pydantic 的实现细节，不应视为由 FastMCP 源码直接证明
- **异步分支**：步骤 3-6（参数拷贝、字符串转换、过滤、TypeAdapter 执行、结果转换）被 `try/except` 包裹，异常转换为 `PromptError(f"Error rendering prompt {self.name}.")`。但步骤 1-2 的必需参数校验在 `try` 块**之外**，其 `ValueError` 会直接传播，不会被包装为 `PromptError`

同步函数通过 `call_sync_fn_in_threadpool()` 在线程池中执行，避免阻塞事件循环。

## 7.5 独立装饰器 @prompt

`@prompt` 装饰器（定义于 `function_prompt.py`）与 `@tool` 结构完全对称，支持四种常见写法：

1. **`@prompt`** — 直接装饰函数（`name_or_fn` 是 `Callable`）
2. **`@prompt()`** — 空括号形式，本质上也是 `name_or_fn=None`
3. **`@prompt("custom_name")`** — 第一个参数为字符串名称
4. **`@prompt(name="x", description="y")`** — `name_or_fn=None`，所有参数为关键字

内部流程：
- 如果 `name_or_fn` 是 `classmethod`，抛出 `TypeError` 并提示正确的装饰器顺序
- 在默认的 `"function"` 装饰器模式下，`attach_metadata()` 将 `PromptMeta` 附加到 `fn.__fastmcp__`（对于 staticmethod 附加到 `fn.__func__.__fastmcp__`）
- 在已弃用的 `"object"` 模式下，`create_prompt()` 直接创建 `FunctionPrompt` 对象

### 7.5.1 PromptMeta

```python
@dataclass(frozen=True, kw_only=True)
class PromptMeta:
    type: Literal["prompt"] = field(default="prompt", init=False)
    name: str | None = None
    version: str | int | None = None
    title: str | None = None
    description: str | None = None
    icons: list[Icon] | None = None
    tags: set[str] | None = None
    meta: dict[str, Any] | None = None
    task: bool | TaskConfig | None = None
    auth: AuthCheck | list[AuthCheck] | None = None
    enabled: bool = True
```

`type` 字段 `init=False`，用于在 `decorators.py` 的 `get_fastmcp_meta()` 中识别元数据类型。`enabled` 字段控制组件是否在注册时被激活。

### 7.5.2 DecoratedPrompt 协议

```python
@runtime_checkable
class DecoratedPrompt(Protocol):
    __fastmcp__: PromptMeta
    def __call__(self, *args, **kwargs) -> Any: ...
```

这个运行时可检查的 Protocol 允许通过 `isinstance(fn, DecoratedPrompt)` 检测函数是否已被 `@prompt` 装饰。

## 7.6 Prompt 与 Tool/Resource 的对称设计

| 维度 | Tool | Resource | Prompt |
|------|------|----------|--------|
| 基类 | `Tool(FastMCPComponent)` | `Resource(FastMCPComponent)` | `Prompt(FastMCPComponent)` |
| KEY_PREFIX | `"tool"` | `"resource"` | `"prompt"` |
| 标识 | `name` | `uri` | `name` |
| 参数表示 | `parameters`（JSON Schema） | URI 模板变量 | `arguments`（PromptArgument 列表） |
| 输出类型 | `ToolResult` | `ResourceResult` | `PromptResult` |
| Schema 生成 | 输入 + 输出 Schema | 仅参数 Schema | 仅参数（→PromptArgument，无原生 Schema） |
| 执行方法 | `run()` | `read()` | `render()` |
| 服务器入口 | `_run()` | `_read()` | `_render()` |
| 结果转换 | `convert_result()` | `convert_result()` | `convert_result()` |
| 元数据类 | `ToolMeta` | `ResourceMeta` | `PromptMeta` |
| DI 处理 | `transform_context_annotations` + `without_injected_parameters` | 同左 | 同左 |
| 后台任务 | `check_background_task()` | 同左 | 同左 |

三个子系统共享同一套 DI 处理、TypeAdapter 验证、同步/异步调度和后台任务路由基础设施。Prompt 的独特之处在于 MCP 协议的字符串参数约束，这要求 `_convert_string_arguments()` 作为额外的类型转换层。

## 7.7 小结

提示词系统的核心挑战在于 MCP 协议的字符串参数约束。`FunctionPrompt` 通过两个机制解决这个问题：`from_function()` 中为非字符串参数在描述中注入 JSON Schema 信息（告诉客户端期望什么格式），`_convert_string_arguments()` 在运行时透明地将字符串转换为实际类型（先 JSON 解析，再 Pydantic coercion）。`render()` 的执行流程（必需参数验证 → 字符串转换 → 参数过滤 → TypeAdapter 验证调用 → 结果转换）与 `FunctionTool.run()` 高度对称，体现了框架的一致性设计。
