# 第四章 · FastMCP 核心类

## 4.1 类定义与继承体系

`FastMCP` 类定义在 `src/fastmcp/server/server.py`：

```python
class FastMCP(
    AggregateProvider,
    LifespanMixin,
    MCPOperationsMixin,
    TransportMixin,
    Generic[LifespanResultT],
):
```

Python 的 MRO（方法解析顺序）由 C3 线性化算法决定。简化来看，声明顺序 `AggregateProvider, LifespanMixin, MCPOperationsMixin, TransportMixin` 意味着 `FastMCP` 自身覆盖的方法优先于所有基类，而 `AggregateProvider` 的方法（如 `_list_tools`、`_get_tool`）优先于 Mixin 中可能定义的同名方法。`Provider` 作为 `AggregateProvider` 的父类也在 MRO 链中，但其精确位置取决于完整的继承图。

每个基类承担一个明确的职责：

- **AggregateProvider**：提供多 Provider 组合能力。FastMCP 通过它管理 `self.providers` 列表，实现 `_list_tools`、`_get_tool` 等方法的并行聚合。
- **LifespanMixin**：生命周期管理，包括用户 lifespan、Docket 后台任务基础设施、Provider lifespan 编排。
- **MCPOperationsMixin**：MCP 协议处理器注册。`_setup_handlers` 将高层方法绑定到底层 SDK 的请求路由表。
- **TransportMixin**：传输层适配。提供 `run`、`run_async`、`run_stdio_async`、`run_http_async` 等方法。

## 4.2 `__init__` 参数详解

`FastMCP.__init__` 接受大量参数，每个都对应服务器的一个配置维度：

### 基础信息

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `name` | `str \| None` | `None` | 服务器名称。`None` 时自动生成随机名。存储在 `self._mcp_server.name` 中。 |
| `instructions` | `str \| None` | `None` | 服务器指令文本，告知 LLM 此服务器的用途和使用方式。 |
| `version` | `str \| int \| float \| None` | `None` | 服务器版本。`None` 时使用 `fastmcp.__version__`。通过 `_coerce_version` 规范化为字符串。 |
| `website_url` | `str \| None` | `None` | 服务器相关网站 URL。 |
| `icons` | `list[mcp.types.Icon] \| None` | `None` | 服务器图标列表。 |

### 认证与安全

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `auth` | `AuthProvider \| None` | `None` | 认证提供者（如 OAuth2）。存储在 `self.auth` 中。 |
| `mask_error_details` | `bool \| None` | `None` | 是否在错误响应中隐藏详细信息。`None` 时使用 `fastmcp.settings.mask_error_details`。 |
| `strict_input_validation` | `bool \| None` | `None` | 是否启用严格输入验证。传递给 SDK 的 `call_tool(validate_input=...)` 装饰器；当传入 `None` 时回落到 `fastmcp.settings.strict_input_validation`，当前默认生效值为 `False`。 |

### 组件注册

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `tools` | `Sequence[Tool \| Callable] \| None` | `None` | 初始工具列表。Callable 通过 `Tool.from_function` 转换。 |
| `on_duplicate` | `DuplicateBehavior \| None` | `None` | 重复注册行为。`None` 时默认 `"warn"`。传递给 `LocalProvider(on_duplicate=...)`。 |

`DuplicateBehavior` 是一个 `Literal["warn", "error", "replace", "ignore"]` 类型：
- `"warn"`：记录警告并替换已有组件（默认行为）
- `"error"`：抛出 `ValueError`
- `"replace"`：静默替换
- `"ignore"`：忽略新注册，保留已有组件

### 中间件与变换

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `middleware` | `Sequence[Middleware] \| None` | `None` | 中间件列表。存储在 `self.middleware` 中。 |
| `providers` | `Sequence[Provider] \| None` | `None` | 额外 Provider 列表。通过 `add_provider` 注册。 |
| `transforms` | `Sequence[Transform] \| None` | `None` | 服务器级变换列表。通过 `add_transform` 注册。 |
| `dereference_schemas` | `bool` | `True` | 是否自动解引用 JSON Schema `$ref`。为 True 时自动添加 `DereferenceRefsMiddleware`，默认作用于 `tools/list` 与 `resources/templates/list`。 |

### 生命周期与任务

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `lifespan` | `LifespanCallable \| Lifespan \| None` | `None` | 自定义生命周期管理器。`None` 时使用 `default_lifespan`（空 yield）。 |
| `tasks` | `bool \| None` | `None` | 是否默认启用后台任务。`None` 时默认 `False`。存储在 `self._support_tasks_by_default`。 |
| `session_state_store` | `AsyncKeyValue \| None` | `None` | 自定义状态存储。`None` 时使用 `MemoryStore()`。 |
| `list_page_size` | `int \| None` | `None` | 列表操作的分页大小。`None` 表示不分页。 |

### 采样

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `sampling_handler` | `SamplingHandler \| None` | `None` | 自定义 LLM 采样处理器。 |
| `sampling_handler_behavior` | `Literal["always", "fallback"] \| None` | `None` | 采样处理器行为模式。`"fallback"` 表示仅在客户端不支持时使用。 |

## 4.3 `__init__` 初始化流程

下图展示了 `__init__` 方法从参数校验到处理器注册的完整初始化流程：

![D04_01 __init__ 流程](../diagrams/D04_01_fastmcp_init.svg)

`__init__` 方法的执行顺序精心编排，确保依赖关系正确：

### 1. 移除参数检查

```python
_check_removed_kwargs(kwargs)
```

v3 移除了大量参数（`host`、`port`、`sse_path`、`debug`、`log_level` 等）。`_REMOVED_KWARGS` 字典为每个被移除的参数提供了迁移说明。

### 2. 调用 `super().__init__()`

触发 `AggregateProvider.__init__`，初始化 `self.providers = []` 和 `self._transforms = []`。

### 3. 配置存储

```python
self._on_duplicate = on_duplicate or "warn"
self._support_tasks_by_default = tasks if tasks is not None else False
self._state_storage = session_state_store or MemoryStore()
self._state_store = PydanticAdapter[StateValue](
    key_value=self._state_storage,
    pydantic_model=StateValue,
    default_collection="fastmcp_state",
)
```

`_state_store` 是一个 `PydanticAdapter[StateValue]`，包装了底层的 `AsyncKeyValue` 存储。`StateValue` 是一个简单的 Pydantic 模型，只有一个 `value: Any` 字段。默认情况下，只有可序列化的值会进入会话级存储；不可序列化的值需要通过 `Context.set_state(..., serializable=False)` 存入请求级状态。

### 4. Provider 注册

```python
self._local_provider = LocalProvider(on_duplicate=self._on_duplicate)
self.add_provider(self._local_provider)  # 永远是第一个 Provider
for p in providers or []:
    self.add_provider(p)
```

`_local_provider` 始终是第一个 Provider，这保证了本地注册组件会最先进入聚合链；但最终返回结果仍要经过 `AggregateProvider` 的版本选择，以及 `FastMCP.get_*()` 的可见性与鉴权过滤，因此“本地组件一定压过外部 Provider”并不是一个绝对规则。

### 5. Transform 注册

```python
for t in transforms or []:
    self.add_transform(t)
```

### 6. LowLevelServer 创建

```python
self._mcp_server = LowLevelServer(
    fastmcp=self,
    name=name or self.generate_name(),
    version=_coerce_version(version) or fastmcp.__version__,
    instructions=instructions,
    website_url=website_url,
    icons=icons,
    lifespan=_lifespan_proxy(fastmcp_server=self),
)
```

`_lifespan_proxy` 创建一个适配器，将 `FastMCP` 的 lifespan 结果桥接到 SDK 的 lifespan 接口。它不会重复执行初始化；如果服务器定义了自定义 lifespan，但外层 `_lifespan_manager()` 尚未运行、`_lifespan_result` 也未设置，proxy 会直接抛出运行时错误，提示调用方没有在支持 lifespan 的方式下启动服务器。

### 7. 初始工具注册

```python
if tools:
    for tool in tools:
        if not isinstance(tool, Tool):
            tool = Tool.from_function(tool)
        self.add_tool(tool)
```

### 8. 中间件设置

```python
self.middleware = list(middleware or [])
if dereference_schemas:
    from fastmcp.server.middleware.dereference import DereferenceRefsMiddleware
    self.middleware.append(DereferenceRefsMiddleware())
```

`DereferenceRefsMiddleware` 默认启用，它会在工具列表和资源模板列表返回时解引用 JSON Schema 中的 `$ref` 引用，确保客户端收到自包含的 Schema。

### 9. 协议处理器注册

```python
self._setup_handlers()
```

调用 `MCPOperationsMixin._setup_handlers`，将 `_list_tools_mcp`、`_call_tool_mcp` 等方法注册为 SDK 的请求处理器。

## 4.4 `_local_provider` 与装饰器委托

`_local_provider` 是一个 `LocalProvider` 实例，存储所有通过装饰器或 `add_*` 方法直接注册的组件。

下图展示了 `tool()`、`resource()`、`prompt()` 装饰器如何统一委托给 `_local_provider` 完成注册：

![D04_02 装饰器分派](../diagrams/D04_02_decorator_dispatch.svg)

### 装饰器委托模式

`FastMCP.tool()` 方法的核心逻辑只有一行委托：

```python
result = self._local_provider.tool(
    name_or_fn,
    name=name,
    version=version,
    # ... 其他参数 ...
    task=task if task is not None else self._support_tasks_by_default,
)
```

注意 `task` 参数的处理：如果用户没有显式指定，则使用服务器级默认值 `self._support_tasks_by_default`。类似地，`resource()` 和 `prompt()` 装饰器也委托给 `_local_provider`。

`tool()` 方法在委托前做了一件额外的事：处理 `app` 参数。如果 `app` 不为 `None` 且不为 `False`，它会写入 `meta["ui"]`。其中 `app is True` 时直接写入 `meta["ui"] = True`；只有传入 `AppConfig` 或等价字典配置时，才会调用 `app_config_to_meta_dict(app)` 转成 MCP Apps 扩展使用的 wire-format。

### 直接注册方法

```python
def add_tool(self, tool: Tool | Callable) -> Tool:
    return self._local_provider.add_tool(tool)

def add_resource(self, resource: Resource | Callable) -> Resource | ResourceTemplate:
    return self._local_provider.add_resource(resource)

def add_prompt(self, prompt: Prompt | Callable) -> Prompt:
    return self._local_provider.add_prompt(prompt)
```

这三个方法完全透传给 `_local_provider`。`add_resource` 的返回类型注意是 `Resource | ResourceTemplate`——如果传入的函数 URI 包含模板参数（如 `{user_id}`），它会被注册为 `ResourceTemplate` 而不是 `Resource`。

## 4.5 执行方法：call_tool / read_resource / render_prompt

这三个方法是 FastMCP 的公共执行入口，它们共享相同的执行模式：

### call_tool 完整流程

```python
async def call_tool(self, name, arguments=None, *, version=None,
                    run_middleware=True, task_meta=None):
```

**步骤 1：中间件执行**

如果 `run_middleware=True`（默认），构建 `MiddlewareContext[CallToolRequestParams]` 并通过 `_run_middleware` 执行中间件链：

```python
mw_context = MiddlewareContext(
    message=mcp.types.CallToolRequestParams(name=name, arguments=arguments or {}),
    source="client", type="request", method="tools/call",
    fastmcp_context=ctx,
)
return await self._run_middleware(mw_context, call_next=lambda context: self.call_tool(
    context.message.name, context.message.arguments or {},
    version=version, run_middleware=False, task_meta=task_meta,
))
```

中间件链终点的 `call_next` 递归调用 `self.call_tool`，但 `run_middleware=False`，避免无限递归。

**步骤 2：遥测 span**

```python
with server_span(f"tools/call {name}", "tools/call", self.name, "tool", name) as span:
```

**步骤 3：Provider 查找**

```python
tool = await self.get_tool(name, version=version)
```

`get_tool` 调用链：`FastMCP.get_tool` → `Provider.get_tool`（应用 Transform 链）→ `AggregateProvider._get_tool`（并行查询所有 Provider）。FastMCP 覆盖的 `get_tool` 还进行 Visibility 过滤和 Auth 检查。

如果普通查找失败，尝试全局键注册表（用于 MCP Apps 的 CallTool 引用）。

**步骤 4：执行**

```python
return await tool._run(arguments or {}, task_meta=task_meta)
```

**步骤 5：错误处理**

- `FastMCPError`：直接重新抛出
- `ValidationError`/`PydanticValidationError`：直接抛出
- `httpx.HTTPStatusError` (429)：转换为 `ToolError("Rate limited...")`
- `httpx.TimeoutException`：转换为 `ToolError("Upstream request timed out...")`
- 其他异常：根据 `self._mask_error_details` 决定是否隐藏详情

需要注意：`read_resource()` 和 `render_prompt()` 的对应分支会显式联合捕获 `(FastMCPError, McpError)` 后直接重新抛出，而 `call_tool()` 在这里没有单独捕获 `McpError`。

### read_resource 流程

`read_resource` 与 `call_tool` 结构相似，但有一个关键区别：它先尝试精确 URI 匹配的具体资源（`self.get_resource(uri)`），失败后尝试模板匹配（`self.get_resource_template(uri)`）。模板匹配成功时，通过 `template.matches(uri)` 提取参数，然后调用 `template._read(uri, params, task_meta=task_meta)`。

### render_prompt 流程

`render_prompt` 与 `call_tool` 结构最相似。查找 prompt 后调用 `prompt._render(arguments, task_meta=task_meta)`。

## 4.6 状态管理

FastMCP 提供了一个简单的键值状态存储，通过 `Context` 对象访问：

```python
# 在工具函数中
async def my_tool(ctx: Context):
    await ctx.set_state("counter", 42)
    value = await ctx.get_state("counter")  # 42
```

底层实现使用 `self._state_store`（`PydanticAdapter[StateValue]`）。`StateValue` 是一个 Pydantic 模型，包装了 `value: Any` 字段。默认使用内存存储（`MemoryStore`），但可以通过 `session_state_store` 参数注入自定义持久化存储（如 Redis）。默认只有可序列化值会持久化到会话级状态；不可序列化值必须显式使用 `serializable=False`，并且只在当前请求内可见。

状态存储的集合名为 `"fastmcp_state"`。FastMCP 默认会复用同一个状态存储后端实例，但状态键会自动加上 `session_id` 前缀，因此可持久化的是“同一会话内的跨请求状态”，而不是所有会话共享同一份状态命名空间。

## 4.7 on_duplicate 行为详解

`on_duplicate` 控制同名组件重复注册时的行为，影响范围是 `_local_provider`：

| 行为 | 触发条件 | 效果 |
|------|----------|------|
| `"warn"` | 注册同名组件 | 记录警告日志，替换已有组件 |
| `"error"` | 注册同名组件 | 抛出 `ValueError` |
| `"replace"` | 注册同名组件 | 静默替换，无日志 |
| `"ignore"` | 注册同名组件 | 忽略新注册，保留已有组件 |

注意：这里的"同名"是指 `key` 相同——即 `name` 和 `version` 都相同。同名不同版本的组件可以共存，这是版本管理机制的核心。

`on_duplicate` 只影响 `LocalProvider` 的行为。`AggregateProvider` 的多 Provider 聚合中，不同 Provider 提供同名组件时，由版本选择机制（最高版本优先）而非 `on_duplicate` 决定结果。

## 4.8 _run_middleware 中间件链

`_run_middleware` 实现了洋葱模型的中间件执行：

```python
async def _run_middleware(self, context, call_next):
    chain = call_next
    for mw in reversed(self.middleware):
        chain = partial(mw, call_next=chain)
    return await chain(context)
```

中间件按 `reversed` 顺序包装——最先添加的中间件在最外层，最先执行。每个中间件接收 `MiddlewareContext` 和 `call_next` 回调，可以：
- 在 `call_next` 之前修改请求（如修改 `context.message`）
- 调用 `call_next(context)` 继续链路
- 在 `call_next` 之后修改响应
- 短路整个链路（不调用 `call_next`，直接返回结果）

`DereferenceRefsMiddleware` 是默认中间件，它会处理 `tools/list` 与 `resources/templates/list` 响应中的 JSON Schema `$ref`。

## 4.9 属性与访问器

FastMCP 通过 `@property` 暴露底层 `LowLevelServer` 的属性：

```python
@property
def name(self) -> str:
    return self._mcp_server.name

@property
def instructions(self) -> str | None:
    return self._mcp_server.instructions

@instructions.setter
def instructions(self, value: str | None) -> None:
    self._mcp_server.instructions = value

@property
def version(self) -> str | None:
    return self._mcp_server.version

@property
def local_provider(self) -> LocalProvider:
    return self._local_provider
```

`local_provider` 属性是公共 API，文档建议用它来移除组件：

```python
mcp.local_provider.remove_tool("my_tool")
mcp.local_provider.remove_resource("data://info")
mcp.local_provider.remove_prompt("my_prompt")
```

## 4.10 Provider 组合：add_provider

`FastMCP.add_provider` 覆盖了 `AggregateProvider.add_provider`，添加了文档但实际逻辑完全委托给父类：

```python
def add_provider(self, provider, *, namespace=""):
    super().add_provider(provider, namespace=namespace)
```

在 `AggregateProvider.add_provider` 中，如果传入的是 `FastMCP` 实例，会自动包装为 `FastMCPProvider`：

```python
if isinstance(provider, FastMCP):
    provider = FastMCPProvider(provider)
if namespace:
    provider = provider.wrap_transform(Namespace(namespace))
self.providers.append(provider)
```

这种自动包装确保了嵌套服务器的中间件在组件执行时被正确调用。`namespace` 参数通过 `wrap_transform(Namespace(namespace))` 实现——返回一个新的 `_WrappedProvider`，原始 Provider 不被修改（不可变变换）。

当前版本中，挂载子服务器的首选入口是 `mount()`：它内部仍然通过 Provider 包装把子 `FastMCP` 接入聚合层。需要“代理服务器”语义时，推荐先用 `create_proxy()` 显式创建代理再挂载；`import_server()` 和 `FastMCP.as_proxy()` 都已处于弃用路径。

## 4.11 Transform 系统

`FastMCP.add_transform` 添加服务器级变换：

```python
def add_transform(self, transform: Transform) -> None:
    self._transforms.append(transform)
```

服务器级 Transform 在所有 Provider 聚合之后应用。这与 Provider 级 Transform 不同——Provider 级 Transform 在单个 Provider 返回结果时就已应用。

Visibility Transform（`enable`/`disable` 方法）也是通过 `_transforms` 实现的：

```python
def enable(self, *, names=None, tags=None, only=False, ...):
    if only:
        self._transforms.append(Visibility(False, match_all=True))  # 先全部禁用
    self._transforms.append(Visibility(True, names=names, tags=tags, ...))

def disable(self, *, names=None, tags=None, ...):
    self._transforms.append(Visibility(False, names=names, tags=tags, ...))
```

后添加的 Transform 覆盖先添加的——因此 `disable` 后 `enable` 同一组件，最终结果是启用。

## 4.12 图表索引

| 图表 ID | 标题 | 说明 |
|---------|------|------|
| D04_01 | __init__ 流程 | `FastMCP.__init__` 从参数校验到处理器注册的完整初始化流程 |
| D04_02 | 装饰器分派 | `tool()`、`resource()`、`prompt()` 装饰器委托 `_local_provider` 的分派路径 |
