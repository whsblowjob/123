# 第01节 · 全景心智模型 (Big-Picture Mental Model)

## 1.1 FastMCP 在 MCP 生态中的位置

MCP (Model Context Protocol) 定义了 MCP 客户端（通常是 LLM 客户端）与外部能力服务之间的通信协议。
Anthropic 官方提供了 Python SDK `mcp`（PyPI 包名 `mcp`），其中包含底层协议实现：
`mcp.server.lowlevel.server.Server` 负责协议握手与消息路由，`mcp.types` 定义了全部协议类型。

**FastMCP 是构建在 `mcp` 包之上的高层封装框架**，独立包名为 `fastmcp`（不是 `mcp.server.fastmcp`）。
它的核心价值是：

1. **装饰器式 API**——用 `@server.tool` / `@server.resource` / `@server.prompt` 替代手动构造协议消息
2. **自动 Schema 生成**——利用 Pydantic 从 Python 函数签名生成 JSON Schema
3. **依赖注入**——基于 `uncalled-for` 库实现 `Context`、`Depends` 等注入
4. **Provider 体系**——可插拔的组件来源，支持本地注册、远程代理、OpenAPI 导入
5. **传输层抽象**——统一 stdio / HTTP (SSE + Streamable HTTP) 两种传输

调用链路概览：

![D01_01 FastMCP 生态位置图](../diagrams/D01_01_fastmcp_in_ecosystem.svg)

```text
用户代码 → FastMCP (装饰器/Server) / LowLevelServer → mcp SDK / MCP 协议 → MCP 客户端 / LLM 应用
```

## 1.2 入口与导出

入口文件：`src/fastmcp/__init__.py`

核心导出：

| 符号 | 来源 | 说明 |
|------|------|------|
| `FastMCP` | `fastmcp.server.server` | 服务端核心类，顶层 `from fastmcp.server.server import FastMCP` 直接导入 |
| `Context` | `fastmcp.server.context` | 请求上下文，依赖注入的主要载体 |
| `Client` | `fastmcp.client` | **懒加载**——仅在首次访问 `fastmcp.Client` 时触发导入 |
| `FastMCPApp` | `fastmcp.server.app` | **懒加载**——可组合 MCP 应用 Provider |
| `settings` | `fastmcp.settings.Settings()` | 全局配置单例 |

### Client 延迟导入优化

`__init__.py` 使用模块级 `__getattr__` 实现懒加载：

```python
def __getattr__(name: str) -> object:
    if name == "Client":
        from fastmcp.client import Client
        return Client
    if name == "FastMCPApp":
        from fastmcp.server.app import FastMCPApp
        return FastMCPApp
    if name == "client":
        return importlib.import_module("fastmcp.client")
    raise AttributeError(...)
```

这样做的原因（代码注释 #3292）：服务端用户不需要为 Client 的导入链付出代价。Client 模块依赖 `httpx`、传输层适配器等大量模块，延迟导入可显著加速 `import fastmcp` 的速度。

`TYPE_CHECKING` 块中仍有 `from fastmcp.client import Client as Client`，确保静态类型检查器（mypy/pyright）能识别该符号。

## 1.3 核心概念总览

FastMCP 的心智模型可以概括为几组核心概念：

![D01_02 核心概念思维导图](../diagrams/D01_02_core_concepts_map.svg)

### 1.3.1 FastMCP 类——中心枢纽

`FastMCP` 是整个框架的入口和控制中心。它同时是：
- **AggregateProvider**：聚合多个 Provider 的组件
- **LifespanMixin**：管理服务器生命周期（startup/shutdown）
- **MCPOperationsMixin**：实现 MCP 协议的各个操作（list_tools, call_tool 等）
- **TransportMixin**：提供 `run()`, `run_http_async()`, `http_app()` 等传输方法

### 1.3.2 三大组件 (Tool / Resource / Prompt)

MCP 协议定义了三种能力类型，FastMCP 对每种都提供了基类 + 函数式子类：

| 组件 | 基类 | 函数式子类 | 模块路径 |
|------|------|-----------|---------|
| Tool | `tools/tool.py::Tool` | `tools/function_tool.py::FunctionTool` | `src/fastmcp/tools/` |
| Resource | `resources/resource.py::Resource` | `resources/function_resource.py::FunctionResource` | `src/fastmcp/resources/` |
| Prompt | `prompts/prompt.py::Prompt` | `prompts/function_prompt.py::FunctionPrompt` | `src/fastmcp/prompts/` |

基类继承自 `FastMCPComponent`（定义于 `utilities/components.py`），提供 `name`、`version`、`tags`、`icons` 等公共属性。
函数式子类（如 `FunctionTool`）包装一个 Python callable，使用 `ParsedFunction`（`tools/function_parsing.py`）提取签名并生成 JSON Schema。

### 1.3.3 Provider 体系

Provider 是组件的来源抽象。核心层次：

```text
Provider (base.py)                  # 基类（可覆盖默认实现）：_list_tools(), _get_tool() 等
├── LocalProvider (local_provider/) # 本地注册：通过装饰器或直接添加
├── AggregateProvider (aggregate.py)# 聚合多个 Provider
├── FastMCPProvider (fastmcp_provider.py) # 包装另一个 FastMCP 实例
├── ProxyProvider (proxy.py)        # 代理远程 MCP 服务
└── OpenAPIProvider (openapi/)      # 从 OpenAPI spec 生成工具
```

**FastMCP 本身继承自 AggregateProvider**，初始化时自动创建一个 `LocalProvider` 作为默认 provider，装饰器注册的组件存入其中。工具执行时，`FastMCP.call_tool()` 会先通过 Provider 链查找工具；如果未命中，还会回退到 `FastMCPApp` 的 global-key registry，以支持 app 后端工具。

### 1.3.4 装饰器模式

`@server.tool`、`@server.resource`、`@server.prompt` 是核心 API。`FastMCP` 在 `server/server.py` 中暴露这些装饰器入口，并将实际注册逻辑委托给 `LocalProvider` 的 mixin（`server/providers/local_provider/decorators/`）。

从源码可直接确认的行为是：

1. 默认 `decorator_mode="function"` 时，装饰器会先在函数上附加 `__fastmcp__` 元数据（`ToolMeta` / `ResourceMeta` / `PromptMeta`）
2. 随后通过 `LocalProvider.add_*()` 完成组件注册；如果启用 `decorator_mode="object"`，则会直接构造组件对象并注册到 `LocalProvider`

`src/fastmcp/decorators.py` 提供了共享工具函数 `get_fastmcp_meta()` 和 `HasFastMCPMeta` 协议。

### 1.3.5 依赖注入

FastMCP 使用 `uncalled-for` 库作为 DI 引擎。顶层重导出模块 `src/fastmcp/dependencies.py`（面向用户的公共 API 层）中执行 `from uncalled_for import Dependency, Depends, Shared`，但核心 DI 实现（`server/dependencies.py`）仅直接使用了 `Dependency` 和 `get_dependency_parameters`，不直接导入 `Depends` 或 `Shared`。

预定义的注入标记（`src/fastmcp/dependencies.py` 重导出自 `server/dependencies.py`）：

| 标记 | 注入内容 |
|------|---------|
| `CurrentContext` | 当前请求的 `Context` 对象 |
| `CurrentFastMCP` | 当前 `FastMCP` 实例 |
| `CurrentAccessToken` | 当前请求/任务的 access token（HTTP 上下文优先，后台任务可从快照恢复） |
| `CurrentRequest` | 当前 HTTP 请求的 Starlette `Request` 对象（仅 HTTP 传输可用） |
| `CurrentHeaders` | 当前 HTTP 请求中经过白名单/排除规则处理后的 headers（默认排除一组敏感/协议相关头；`CurrentHeaders()` 会显式包含 `authorization`。无 HTTP 请求时返回空字典） |
| `Progress` | 进度报告回调 |
| `CurrentDocket` / `CurrentWorker` | 后台任务依赖（需 `fastmcp[tasks]`，安装 `pydocket`，且存在活跃的 Docket/Worker 上下文） |

工具函数在调用前，DI 引擎会检查参数类型注解，自动注入匹配的依赖，并从 JSON Schema 中剔除这些参数（`without_injected_parameters()`）。

### 1.3.6 传输层

`TransportMixin`（`server/mixins/transport.py`）提供多种运行方式：

- `run()` / `run_async()`：自动选择传输（默认 stdio）
- `run_http_async()`：启动 HTTP 服务（Streamable HTTP 或 SSE）
- `http_app()`：返回 Starlette ASGI 应用，可嵌入其他框架

底层通过 `LowLevelServer`（`server/low_level.py`，继承自 `mcp.server.lowlevel.server.Server`）处理 MCP 协议消息的序列化/反序列化和会话管理。

## 1.4 FastMCP 继承链

`FastMCP` 的类定义（`server/server.py`）：

```python
class FastMCP(
    AggregateProvider,     # 组件聚合
    LifespanMixin,         # 生命周期管理
    MCPOperationsMixin,    # MCP 操作实现
    TransportMixin,        # 传输方法
    Generic[LifespanResultT],
):
```

继承链详图如下。Python MRO 顺序从左到右，`AggregateProvider` 最先被搜索。`AggregateProvider` 自身继承自 `Provider`（基类）。

![D01_03 继承链类图](../diagrams/D01_03_inheritance_chain.svg)

## 1.5 使用模式：从装饰器到协议

典型使用流程：

```text
1. 用户创建 FastMCP 实例
   └── __init__ 中创建 LocalProvider，加入 self.providers 列表

2. 用户用 @server.tool 注册函数
   └── 装饰器创建 FunctionTool，存入 LocalProvider 的统一 `_components` 存储

3. 用户调用 server.run()
   └── TransportMixin 根据传输类型启动传输（LowLevelServer 已在 __init__ 中创建为 self._mcp_server）
   └── _setup_handlers() 已在 __init__ 中注册 MCP 协议处理器（list_tools → MCPOperationsMixin._list_tools_mcp）
   └── MCPOperationsMixin 调用 AggregateProvider.list_tools() 聚合所有 Provider 的组件
   └── 返回序列化的 MCP 协议响应
```

## 1.6 关键实现点

### Pydantic 在 Schema 管线中的作用

MCP 协议要求工具提供 JSON Schema 描述其参数。FastMCP 使用 Pydantic 的 `TypeAdapter` 将 Python 函数签名转换为 JSON Schema（见 `tools/function_parsing.py::ParsedFunction`）。从源码可以直接看到它承担了几项核心职责：

1. **Pydantic v2 原生支持 JSON Schema 生成**——`TypeAdapter.json_schema()` 直接产出合规 schema
2. **自动验证**——调用工具时可用同一 `TypeAdapter` 验证输入参数
3. **丰富的类型支持**——`Annotated[str, Field(description=...)]` 可直接映射到 schema 的 description 字段

### uncalled-for 在 DI 管线中的作用

`uncalled-for` 提供 `Depends`、`Shared`、`Dependency` 等原语。结合 `server/dependencies.py` 的实现，源码能直接证明 FastMCP 通过它完成了以下能力：

1. **无框架绑定**——不依赖 ASGI/HTTP 栈，可在 stdio 传输下工作
2. **参数级注入**——直接在函数签名中声明依赖类型，DI 引擎自动识别并注入
3. **SharedContext 支持**——`uncalled_for.SharedContext` 提供请求范围的共享状态

## 1.7 图表索引

| 图表 ID | 标题 | 说明 |
|---------|------|------|
| D01_01 | FastMCP 生态位置图 | 展示从用户代码到 MCP 客户端 / LLM 应用的完整调用链 |
| D01_02 | 核心概念思维导图 | FastMCP 类为中心，展示主要概念域及其关系 |
| D01_03 | 继承链类图 | FastMCP 的多继承结构及各 Mixin 职责 |
