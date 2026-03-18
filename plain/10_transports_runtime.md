# 第10章：传输层与运行时

## 10.1 概述

FastMCP 支持三种传输协议：**stdio**（进程间管道）、**SSE**（Server-Sent Events）和 **streamable-http**（可流式 HTTP）。传输层的选择和启动由 `TransportMixin` 管理，底层协议处理由 `LowLevelServer` 包装 MCP SDK 实现。

## 10.2 TransportMixin

### 10.2.1 入口方法

`server/mixins/transport.py` 定义了 `TransportMixin`，提供以下方法：

| 方法 | 说明 |
|---|---|
| `run(transport, ...)` | 同步入口，内部调用 `anyio.run(self.run_async(...))` |
| `run_async(transport, ...)` | 异步入口，根据 transport 参数分发 |
| `run_stdio_async(...)` | stdio 传输实现 |
| `run_http_async(transport, ...)` | HTTP 系传输实现（sse / streamable-http） |
| `http_app(...)` | 创建 Starlette ASGI 应用，不启动服务器 |
| `custom_route(path, methods)` | 装饰器，注册自定义 HTTP 路由 |

### 10.2.2 Transport 类型

```python
Transport = Literal["stdio", "sse", "streamable-http", "http"]
```

- `"http"` 是 `"streamable-http"` 的别名
- 默认值来自 `fastmcp.settings.transport`

### 10.2.3 run_async 分发逻辑

```python
async def run_async(self, transport=None, ...):
    if transport is None:
        transport = fastmcp.settings.transport
    if transport == "stdio":
        await self.run_stdio_async(...)
    elif transport in {"http", "sse", "streamable-http"}:
        await self.run_http_async(transport=transport, ...)
```

下图展示了三种传输协议的选择与分发路径：

![D10_01 传输选择](../diagrams/D10_01_transport_selection.svg)

## 10.3 stdio 传输

### 10.3.1 实现

`run_stdio_async()` 流程：

1. 显示服务器 banner（可选）
2. 设置 `_current_transport` ContextVar 为 `"stdio"`
3. 进入 `_lifespan_manager()` 上下文
4. 通过 MCP SDK 的 `stdio_server()` 获取 `read_stream` / `write_stream`
5. 调用 `self._mcp_server.run(read_stream, write_stream, ...)`
6. 退出时重置 transport ContextVar

### 10.3.2 特点

- **无认证**：stdio 通过进程管道通信，不需要 HTTP 认证
- **stateless 模式**：可选的 `stateless=True` 跳过 session 初始化
- **日志级别控制**：通过 `temporary_log_level()` 临时调整

## 10.4 HTTP 传输

### 10.4.1 Starlette ASGI 应用

`http_app()` 方法根据 transport 类型调用不同的工厂函数：

```python
if transport in ("streamable-http", "http"):
    return create_streamable_http_app(server=self, ...)
elif transport == "sse":
    return create_sse_app(server=self, ...)
```

返回类型为 `StarletteWithLifespan`（继承自 `Starlette`），暴露 `lifespan` 属性用于 ASGI 集成。

### 10.4.2 streamable-http

`create_streamable_http_app()`（`server/http.py`）创建基于 `StreamableHTTPSessionManager` 的应用：
- 使用 `StreamableHTTPASGIApp` 包装，提供更友好的错误信息
- 支持 `event_store` 参数启用 streamable-http 下的事件恢复 / 断线后续传
- 支持 `stateless_http` 模式（每个请求独立 session）
- 支持 `json_response` 模式
- 每个 HTTP 请求都会先经过 `RequestContextMiddleware`，由它把当前 `Request` 与传输类型写入 ContextVar
- 应用 lifespan 会运行 `session_manager.run()`；因此 streamable-http 的会话管理是在 ASGI 应用生命周期内启动的，而不是 `run_http_async()` 启动时直接全局设置 transport

### 10.4.3 SSE

`create_sse_app()` 创建基于 `SseServerTransport` 的应用：
- 分离 SSE 端点路径（`sse_path`）和消息路径（`message_path`）
- **不支持** stateless 模式

下图对比了 stdio、SSE 和 streamable-http 三种运行时的差异：

![D10_03 运行时对比](../diagrams/D10_03_transport_runtime_comparison.svg)

### 10.4.4 认证集成

HTTP 传输在两层集成 `AuthProvider`：
- 仅在 `server.auth` 非 None 时启用
- 应用级 `auth.get_middleware()` 默认返回 `AuthenticationMiddleware(backend=BearerAuthBackend(auth))` 与 `AuthContextMiddleware`，前者负责调用 `AuthProvider.verify_token()`，后者把认证上下文写入请求作用域
- MCP 端点本身再由 `RequireAuthMiddleware` 包裹，负责拒绝未认证请求并检查 `required_scopes`
- stdio 传输跳过认证（`_get_auth_context()` 返回 `skip_auth=True`）

### 10.4.5 run_http_async

```python
async def run_http_async(self, transport="http", host=None, port=None, ...):
    app = self.http_app(transport=transport, ...)
    async with self._lifespan_manager():
        config = uvicorn.Config(app, host=host, port=port, ...)
        server = uvicorn.Server(config)
        await server.serve()
```

关键配置：
- `timeout_graceful_shutdown=0`：快速关闭
- `ws="websockets-sansio"`：WebSocket 后端
- 日志级别与 FastMCP 设置对齐

### 10.4.6 自定义 HTTP 路由

```python
@server.custom_route("/health", methods=["GET"])
async def health_check(request: Request) -> Response:
    return JSONResponse({"status": "ok"})
```

路由存储在 `_additional_http_routes` 列表中，通过 `_get_additional_http_routes()` 在创建 ASGI 应用时注入。

## 10.5 LowLevelServer

### 10.5.1 定位

`server/low_level.py` 中的 `LowLevelServer` 继承自 MCP SDK 的 `Server`，是 FastMCP 与 SDK 之间的桥梁。

### 10.5.2 核心增强

1. **弱引用 FastMCP**：通过 `_fastmcp_ref` 避免循环引用
2. **通知选项**：默认启用 `prompts_changed`, `resources_changed`, `tools_changed`
3. **任务能力**：`get_capabilities()` 覆盖，将 tasks 设为一等能力字段（非 experimental）
4. **MCP Apps 扩展**：在 capabilities 中声明 `io.modelcontextprotocol/ui` 支持

### 10.5.3 run() 覆盖

```python
async def run(self, read_stream, write_stream, initialization_options, ...):
    async with AsyncExitStack() as stack:
        lifespan_context = await stack.enter_async_context(self.lifespan(self))
        session = await stack.enter_async_context(
            MiddlewareServerSession(self.fastmcp, read_stream, write_stream, ...)
        )
        async with anyio.create_task_group() as tg:
            session._subscription_task_group = tg
            async for message in session.incoming_messages:
                tg.start_soon(self._handle_message, message, session, ...)
```

关键：使用 `MiddlewareServerSession` 替代标准 `ServerSession`。

### 10.5.4 MiddlewareServerSession

下图展示了 `MiddlewareServerSession` 如何在初始化请求中通过中间件链捕获 `InitializeResult`：

![D10_05 初始化中间件捕获](../diagrams/D10_05_initialize_middleware_capture.svg)

继承 `ServerSession`，覆盖 `_received_request()`：

- **初始化请求**：通过 FastMCP 中间件链处理（`on_initialize`），使用 `capturing_respond` 技巧捕获 InitializeResult 供中间件访问
- **其他请求**：回退到标准处理

### 10.5.5 自定义请求处理器注册

`LowLevelServer` 提供覆盖的 `read_resource()` 和 `get_prompt()` 装饰器，使这两个处理器可以返回 `CreateTaskResult`，并在内部包装为 `ServerResult`。

## 10.6 MCPOperationsMixin

### 10.6.1 _setup_handlers()

在 `FastMCP.__init__` 中调用，注册 MCP 协议处理器到 `LowLevelServer`：

```python
self._mcp_server.list_tools()(self._list_tools_mcp)
self._mcp_server.list_resources()(self._list_resources_mcp)
self._mcp_server.list_prompts()(self._list_prompts_mcp)
# list_resource_templates 直接注册到 request_handlers（SDK 装饰器不传 request）
self._mcp_server.call_tool(validate_input=...)(self._call_tool_mcp)
self._mcp_server.read_resource()(self._read_resource_mcp)
self._mcp_server.get_prompt()(self._get_prompt_mcp)
```

### 10.6.2 类型注解限制

SDK 注册的处理器不能使用 `self: FastMCP` 类型标注（因为 SDK 的 `get_type_hints()` 在运行时无法解析 `FastMCP`），改用 `cast("FastMCP", self)` 在方法体内转换。

### 10.6.3 分页支持

所有 `_list_*_mcp` 方法支持分页：
- 通过 `_apply_pagination(items, cursor, page_size)` 实现
- `page_size` 来自 `server._list_page_size`
- 游标无效时抛出 `McpError`

### 10.6.4 版本与任务元数据提取

`_call_tool_mcp` 等方法从请求上下文提取：
- **版本**：`ctx.meta.fastmcp.version` → `VersionSpec`
- **任务元数据**：当 `ctx.experimental.is_task` 为真时，从 `ctx.experimental.task_metadata` 中提取当前可见字段（当前实现主要是 `ttl`），再构造 `TaskMeta(ttl=...)`

## 10.7 认证流程

### 10.7.1 HTTP 认证

```text
客户端 → HTTP 请求 → AuthenticationMiddleware(BearerAuthBackend)
    → AuthProvider.verify_token() → AuthenticatedUser → request.scope["user"]
    → AuthContextMiddleware → request.scope["auth"]
    → RequireAuthMiddleware（端点保护 / scope 检查）
    → MCP 请求处理 → get_access_token() 读取 scope
```

下图展示了认证在 HTTP 与 stdio 两条路径上的分支处理：

![D10_04 认证分支](../diagrams/D10_04_auth_branching.svg)

### 10.7.2 stdio 跳过认证

`_get_auth_context()` 检查 `_current_transport` ContextVar：
- `"stdio"` → 返回 `(skip_auth=True, token=None)`
- HTTP → 返回 `(skip_auth=False, token=get_access_token())`；其中 `token` 可能是 `AccessToken`，也可能在未认证上下文中为 `None`

## 10.8 服务器启停生命周期

### 10.8.1 启动序列

1. `run()` / `run_async()` 调用
2. `stdio` 路径设置 transport ContextVar；HTTP / SSE 路径改由 `RequestContextMiddleware` 在每个请求进入时设置
3. `_lifespan_manager()` 进入：执行用户 Lifespan、初始化 Docket
4. `stdio`：`stdio_server()` 打开管道，随后 `_mcp_server.run()` 进入消息循环
5. `sse`：`uvicorn.Server.serve()` 启动 ASGI 应用；每个 SSE 连接建立时才调用 `_mcp_server.run()`
6. `streamable-http` / `http`：`uvicorn.Server.serve()` 启动 ASGI 应用；单个请求由 `StreamableHTTPSessionManager` 处理，并在 app lifespan 中运行 `session_manager.run()`，而不是在启动时直接进入 `_mcp_server.run()`
7. 会话建立后，由 `MiddlewareServerSession` 或 HTTP session manager 分发请求

下图展示了完整的启动与关闭时序：

![D10_02 启动关闭时序](../diagrams/D10_02_startup_shutdown.svg)

### 10.8.2 关闭序列

1. stdio 消息循环结束，或 HTTP 服务器停止接收请求
2. `uvicorn.Server` 优雅关闭（HTTP 传输，`timeout_graceful_shutdown=0`）
3. `_lifespan_manager()` 退出：清理 Docket、执行用户 Lifespan 清理代码
4. `stdio` 路径重置 transport ContextVar；HTTP / SSE 的请求级 transport 上下文随请求结束清理
