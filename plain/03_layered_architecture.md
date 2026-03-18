# 第三章 · 分层架构

## 3.1 五层架构概览

FastMCP 的代码库可以被理解为五个清晰分离的层次。这个分层更适合作为理解代码的抽象视图，而不是严格的单向依赖规则。自上而下分别是：

- **第 1 层：用户 API 层** —— 开发者直接交互的接口
- **第 2 层：组件模型层** —— Tool/Resource/Prompt 的类型系统
- **第 3 层：Provider 层** —— 组件的发现、组合与变换
- **第 4 层：MCP 协议层** —— JSON-RPC 协议实现与会话管理
- **第 5 层：传输层** —— stdio/SSE/streamable-http 通信

![D03_01 五层架构图](../diagrams/D03_01_five_layers.svg)

下面逐层剖析。

## 3.2 第 1 层：用户 API

用户 API 层是开发者编写 MCP 服务器时唯一需要直接接触的层。它由 `FastMCP` 类暴露的公共方法和装饰器构成。

### 装饰器：@tool、@resource、@prompt

```python
mcp = FastMCP("MyServer")

@mcp.tool
def add(a: int, b: int) -> int:
    """Add two numbers."""
    return a + b

@mcp.resource("data://config")
def get_config() -> str:
    return '{"key": "value"}'

@mcp.prompt
def analyze(topic: str) -> list[Message]:
    return [Message(f"Please analyze: {topic}")]
```

这三个装饰器都定义在 `server/server.py` 的 `FastMCP` 类中，但实际逻辑全部委托给 `self._local_provider`。以 `tool()` 为例，它支持五种调用模式：`@mcp.tool`、`@mcp.tool()`、`@mcp.tool("name")`、`@mcp.tool(name="name")`、`mcp.tool(fn, name="name")`。无论哪种模式，最终都调用 `self._local_provider.tool(...)`，后者创建 `FunctionTool` 实例并注册到 `LocalProvider` 内部存储。

### 直接注册方法

```python
mcp.add_tool(my_tool_instance)
mcp.add_resource(my_resource_instance)
mcp.add_prompt(my_prompt_instance)
```

这些方法同样委托给 `_local_provider`（例如 `add_tool` 最终调用 `self._local_provider.add_tool(tool)`）。

### 执行方法

```python
result = await mcp.call_tool("add", {"a": 1, "b": 2})
result = await mcp.read_resource("data://config")
result = await mcp.render_prompt("analyze", {"topic": "AI"})
```

这三个方法是 FastMCP 的**公共执行入口**。它们负责：构建 `MiddlewareContext` → 执行中间件链 → Provider 查找 → 组件执行 → 结果返回。每个方法都有 `run_middleware` 参数（默认 True），以及 `task_meta` 参数支持后台任务执行。

### Context 对象

`Context`（`server/context.py`）是注入到工具/资源/提示函数中的请求上下文：

```python
@mcp.tool
async def smart_tool(query: str, ctx: Context) -> str:
    await ctx.info(f"Processing: {query}")
    await ctx.report_progress(50, 100)
    config = await ctx.read_resource("data://config")
    return f"Done: {config}"
```

`Context` 通过 `ContextVar` 实现请求级作用域。它持有对 `FastMCP` 实例的引用（通过弱引用避免循环引用）和当前 `ServerSession`。核心能力包括：日志发送、进度报告、资源与提示词访问、LLM 采样、交互式采集（Elicitation）、状态存取、和会话级可见性控制。

## 3.3 第 2 层：组件模型

组件模型层定义了三种 MCP 原语的类型系统。所有组件都继承自 `FastMCPComponent`（`utilities/components.py`）。

### FastMCPComponent 基类

`FastMCPComponent` 继承自 `FastMCPBaseModel`（Pydantic BaseModel），定义了所有组件共享的字段：

- `name: str` —— 组件名称
- `version: str | None` —— 可选版本标识符（字符串化存储）
- `title: str | None` —— 人类可读标题
- `description: str | None` —— 描述文本
- `icons: list[Icon] | None` —— 图标列表
- `tags: set[str]` —— 分类标签
- `meta: dict[str, Any] | None` —— 额外元数据
- `task_config: TaskConfig` —— 后台任务配置

`key` 属性（如 `tool:add@v1`）用于在 Provider 存储和 Docket 任务注册中唯一标识组件。`get_span_attributes()` 方法返回遥测 span 属性。

### Tool 层次

```text
FastMCPComponent
  └── Tool (tool.py)
        ├── FunctionTool (function_tool.py) ← 最常用
        └── TransformedTool (tool_transform.py)
```

`Tool` 添加了工具特有字段：`parameters`（JSON Schema）、`output_schema`、`annotations`（ToolAnnotations）、`execution`（ToolExecution，SEP-1686 任务执行配置）、`auth`、`timeout`。虚方法 `run(arguments) -> ToolResult`（raises `NotImplementedError`）由子类覆盖实现——注意 `Tool` 未使用 `ABC`/`@abstractmethod`。

`FunctionTool` 持有 `fn: Callable` 和 `return_type`。其 `run` 实现流程：
1. 通过 `without_injected_parameters` 过滤参数（移除 Context、Depends 等注入参数）
2. 使用 Pydantic TypeAdapter 验证参数
3. 注入依赖（`Context` 参数会被重写为 `CurrentContext()` / `OptionalCurrentContext()`，其他 `Dependency` 默认值由 `resolve_dependencies()` 解析）
4. 调用底层函数（同步函数通过 `call_sync_fn_in_threadpool` 在线程池中执行）
5. 将返回值转换为 `ToolResult`（字符串→TextContent，Image→ImageContent，等等）

`TransformedTool` 对已有工具进行变换：重命名、参数映射、描述覆盖。它持有对源工具的引用，在 `run` 时先变换参数再委托给源工具。

### Resource 层次

```text
FastMCPComponent
  └── Resource (resource.py)
        └── FunctionResource (function_resource.py)
  └── ResourceTemplate (template.py)
```

`Resource` 添加了 `uri: AnyUrl`、`mime_type: str`、`annotations: Annotations | None`。`read() -> str | bytes | ResourceResult` 是需子类覆盖的读取接口（raises `NotImplementedError`）。

`ResourceTemplate` 不直接继承 `Resource`，而是独立继承 `FastMCPComponent`。它的 `uri_template` 字段存储模板字符串。`matches(uri)` 方法通过 `match_uri_template()` 调用 `build_regex()` 动态构建正则表达式来匹配 URI 并返回参数字典。基类 `ResourceTemplate._read(uri, params, task_meta)` 会先 `create_resource(uri, params)`，再调用生成资源对象的 `read()`；`FunctionResourceTemplate._read()` 则直接走函数式模板的读取路径，跳过临时资源创建。

### Prompt 层次

```text
FastMCPComponent
  └── Prompt (prompt.py)
        └── FunctionPrompt (function_prompt.py)
```

`Prompt` 添加了 `arguments: list[PromptArgument]`。`render(arguments) -> str | list[Message | str] | PromptResult` 是子类实现接口；`_render(arguments, task_meta)` 是服务器入口，负责任务路由并返回 `PromptResult | CreateTaskResult`。`FunctionPrompt` 将函数调用结果规范化为 `PromptResult`（包含 `messages: list[Message]` 和可选的 `description`）。

## 3.4 第 3 层：Provider

Provider 层是组件的发现和分发引擎。

### Provider 基类（`server/providers/base.py`）

`Provider` 是所有组件源的基类（有可覆盖的默认实现，未使用 `ABC`/`@abstractmethod`）。它定义了两级方法：

- **内部方法**（`_list_tools`、`_get_tool` 等）—— 子类覆盖这些方法提供原始组件
- **公共方法**（`list_tools`、`get_tool` 等）—— 基类实现，在内部方法结果上应用 Transform 链

Transform 链的应用方式值得注意：

```python
async def list_tools(self) -> Sequence[Tool]:
    tools = await self._list_tools()
    for transform in self.transforms:
        tools = await transform.list_tools(tools)
    return tools
```

对于 `get_tool`，Transform 链以函数组合方式构建：

```python
async def get_tool(self, name, version=None):
    async def base(n, version=None):
        return await self._get_tool(n, version)
    chain = base
    for transform in self.transforms:
        chain = partial(transform.get_tool, call_next=chain)
    return await chain(name, version=version)
```

这种设计允许 Transform 修改查找的名称（如 Namespace Transform 需要从 `api_toolname` 中剥离前缀 `api_` 再传给 `call_next`）。

### LocalProvider

`LocalProvider` 继承 `Provider` 和三个装饰器 Mixin（`ToolDecoratorMixin`、`ResourceDecoratorMixin`、`PromptDecoratorMixin`）。当前实现使用统一组件字典存储所有组件，再按类型过滤：

```python
self._components: dict[str, FastMCPComponent] = {}  # prefixed key -> component
```

`_list_tools()`、`_list_resources()`、`_list_resource_templates()`、`_list_prompts()` 会从 `_components.values()` 中按 `isinstance` 过滤出对应类型。`on_duplicate` 参数控制同键组件重复注册时的行为：`"error"` 抛出异常、`"warn"` 警告并替换、`"replace"` 静默替换、`"ignore"` 忽略新注册。

### AggregateProvider

`AggregateProvider` 继承 `Provider`，维护 `providers: list[Provider]`。其 `_list_*` 方法使用 `gather` 并行查询所有子 Provider：

```python
async def _list_tools(self):
    results = await gather(*[p.list_tools() for p in self.providers], return_exceptions=True)
    return self._collect_list_results(results, "list_tools")
```

注意这里调用的是子 Provider 的 `list_tools()`（公共方法），这意味着每个子 Provider 自己的 Transform 链先行应用。AggregateProvider 自身的 Transform 则在 `list_tools()` 公共方法中再次应用，形成"Provider Transform → Aggregate Transform"的两级变换。

`_get_*` 方法同样并行查询，但使用 `_get_highest_version_result` 从所有非 None 结果中选择最高版本。这是版本管理的核心机制。

`add_provider` 方法在添加 FastMCP 实例时自动包装为 `FastMCPProvider`，确保子服务器的中间件在组件执行时被正确调用。

### FastMCPProvider

当 FastMCP 服务器 A 被挂载到服务器 B 时，A 被 `FastMCPProvider` 包装。`FastMCPProvider` 通过调用 A 的 `list_tools`、`call_tool` 等方法来提供组件，这意味着 A 的中间件链会在组件执行时运行。它还创建了特殊的代理组件类（`FastMCPProviderTool`、`FastMCPProviderResource` 等），这些类在 `_run` 时委托给子服务器的执行方法。

### ProxyProvider

`ProxyProvider` 通过 `Client` 连接远程 MCP 服务器。它持有一个 `client_factory`（`Callable[[], Client]` 或 `Callable[[], Awaitable[Client]]`），在 `lifespan` 中创建连接。远程组件被包装为本地代理对象（`ProxyTool`、`ProxyResource` 等），执行时通过 Client 转发请求。

## 3.5 第 4 层：MCP 协议

协议层负责将 FastMCP 的高层操作映射到 MCP 协议的 JSON-RPC 消息。

### LowLevelServer

`LowLevelServer`（`server/low_level.py`）继承 `mcp.server.lowlevel.server.Server`。它是 FastMCP 和 `mcp` SDK 之间的桥梁。关键扩展：

1. **MiddlewareServerSession**：覆盖 SDK 的 `ServerSession`，拦截 `initialize` 请求使其通过中间件链。它还提供 `client_supports_extension` 方法检查客户端扩展支持。

2. **覆盖 `run` 方法**：使用 `MiddlewareServerSession` 替代标准 `ServerSession`。消息循环中，每个消息通过 `tg.start_soon` 在单独的任务中处理，实现并发请求处理。

3. **覆盖 `get_capabilities`**：将 Tasks（SEP-1686）声明为一等能力字段，并在 `capabilities.extensions` 中声明 MCP Apps 扩展支持。

### MCPOperationsMixin

`MCPOperationsMixin`（`server/mixins/mcp_operations.py`）负责将 SDK 的请求处理器注册与 FastMCP 的高层方法连接：

```python
def _setup_handlers(self):
    self._mcp_server.list_tools()(self._list_tools_mcp)
    self._mcp_server.call_tool(validate_input=self.strict_input_validation)(self._call_tool_mcp)
    self._mcp_server.read_resource()(self._read_resource_mcp)
    # ...
```

`_list_tools_mcp` 方法从 `self.list_tools()` 获取工具列表，通过 `dedupe_with_versions` 去重，然后将每个 `Tool` 转换为 `mcp.types.Tool`（wire-format）。分页通过 `_apply_pagination` 实现。

`_call_tool_mcp` 作为 `call_tool` 的线格式适配入口，会接收 SDK 传入的 `key` 和 `arguments`，并尝试从当前 request context 中提取版本信息与 SEP-1686 的 task metadata。随后它调用 `self.call_tool(key, arguments, version=..., task_meta=...)`：同步结果走 `result.to_mcp_result()`，后台任务分支则直接返回 `CreateTaskResult`。

## 3.6 第 5 层：传输

传输层由 `TransportMixin`（`server/mixins/transport.py`）和 `server/http.py` 共同实现。

### stdio 传输

`run_stdio_async` 方法使用 `mcp.server.stdio.stdio_server` 创建读写流，然后调用 `self._mcp_server.run(read_stream, write_stream, init_options)` 启动会话循环。stdio 传输通过 `set_transport("stdio")` 标记当前传输类型，auth 检查在 stdio 模式下被跳过（`_get_auth_context` 返回 `skip_auth=True`）。

### SSE 传输

`create_sse_app`（`server/http.py`）创建基于 Starlette 的 ASGI 应用。客户端通过 HTTP 长连接接收 Server-Sent Events，通过 POST 请求发送消息。

### streamable-http 传输

`create_streamable_http_app()` 在仓库中实现为基于 `StreamableHTTPSessionManager` 的 HTTP 应用工厂。FastMCP 当前默认的 `transport` 是 `"stdio"`；如果要使用 `"streamable-http"`（或其别名 `"http"`），需要在运行时显式指定。HTTP / SSE 请求进入时，传输类型由 `RequestContextMiddleware` 按请求设置，而不是由 `run_http_async()` 在启动时全局设置。

### 自定义 HTTP 路由

`TransportMixin` 支持通过 `custom_route()` 添加自定义 HTTP 端点到 ASGI 应用。这允许在同一个服务中同时提供 MCP 协议和自定义 REST API。

## 3.7 请求下行流程

以下以一个**同步、无 task metadata** 的 `tools/call` 请求为例，说明最常见的下行流程：

**第 5 层（传输）**：JSON-RPC 消息 `{"method": "tools/call", "params": {"name": "add", "arguments": {"a": 1, "b": 2}}}` 通过 stdio/HTTP 到达。

**第 4 层（协议）**：`mcp` SDK 解析消息为 `CallToolRequest`。消息由 `LowLevelServer._handle_message` 分发到已注册的 handler；`MiddlewareServerSession` 负责初始化请求等会话侧拦截。

**第 4 层→第 1 层（MCPOperationsMixin）**：`_call_tool_mcp` 被调用。对这个同步示例而言，可将其理解为拿到 `key="add"` 与 `arguments={"a": 1, "b": 2}` 后调用 `self.call_tool("add", {"a": 1, "b": 2})`；更完整地说，真实实现还会尝试从 request context 中提取 `version` / `task_meta` 并一起传入。

**第 1 层（用户 API）**：`FastMCP.call_tool` 构建 `MiddlewareContext`，执行中间件链。

**第 3 层（Provider）**：中间件链终点调用 `self.get_tool("add")`。`AggregateProvider._get_tool` 并行查询所有子 Provider。`LocalProvider._get_tool` 在统一的 `_components` 存储中筛选 `Tool.name == "add"` 的组件，并按版本选择最高匹配项。Transform 链应用（可能有命名空间变换）。Visibility 过滤检查组件是否启用。Auth 检查验证权限。如果 Provider 链未命中，`FastMCP.call_tool()` 还会回退到 `FastMCPApp` 的 global-key registry。

**第 2 层（组件模型）**：找到 `FunctionTool` 实例。调用 `tool._run({"a": 1, "b": 2})`。`_run` 检查后台任务路由（无 `task_meta`，直接执行）。调用 `tool.run({"a": 1, "b": 2})`。`FunctionTool.run` 验证参数、注入依赖、调用底层函数 `add(1, 2)`、将返回值 `3` 转换为 `ToolResult(content=[TextContent(text="3")])`。

**上行返回**：在这个同步示例里，`ToolResult` 沿中间件链返回 → `_call_tool_mcp` 调用 `result.to_mcp_result()` 适配为 MCP 工具结果（`list[ContentBlock]` / `(content, structuredContent)` / `CallToolResult`）→ 通过传输层发送给客户端。若该请求走后台任务分支，则 `_call_tool_mcp` 会直接返回 `CreateTaskResult`。

![D03_02 请求下行时序](../diagrams/D03_02_request_flow_down.svg)

## 3.8 关键类继承图

```text
object
├── Provider (server/providers/base.py)
│   ├── AggregateProvider (server/providers/aggregate.py)
│   │   └── FastMCP (server/server.py)  ← 同时混入 LifespanMixin, MCPOperationsMixin, TransportMixin
│   ├── LocalProvider (server/providers/local_provider/)  ← 混入 ToolDecoratorMixin 等
│   │   └── FileSystemProvider (server/providers/filesystem.py)
│   ├── FastMCPProvider (server/providers/fastmcp_provider.py)
│   ├── ProxyProvider (server/providers/proxy.py)
│   └── _WrappedProvider (server/providers/wrapped_provider.py)
│
├── FastMCPComponent (utilities/components.py)
│   ├── Tool (tools/tool.py)
│   │   ├── FunctionTool (tools/function_tool.py)
│   │   └── TransformedTool (tools/tool_transform.py)
│   ├── Resource (resources/resource.py)
│   │   └── FunctionResource (resources/function_resource.py)
│   ├── ResourceTemplate (resources/template.py)
│   └── Prompt (prompts/prompt.py)
│       └── FunctionPrompt (prompts/function_prompt.py)
│
└── mcp.server.lowlevel.server.Server
    └── LowLevelServer (server/low_level.py)
```

![D03_03 类继承图](../diagrams/D03_03_class_hierarchy.svg)

这个继承图清晰地展示了 FastMCP 的双轴设计：Provider 轴负责组件的发现和组合，Component 轴负责组件的类型和行为。两者通过 `Provider._list_*/._get_*` 方法连接——Provider 返回 Component 实例，Component 实例自行执行。
