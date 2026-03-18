# 第12章：测试、边界与扩展

## 12.1 概述

本章从三个维度审视 FastMCP：测试基础设施、边界条件处理和扩展点设计。这些内容帮助开发者理解如何测试基于 FastMCP 的应用、如何避免常见陷阱、以及如何在不修改核心代码的情况下扩展功能。

## 12.2 测试结构

### 12.2.1 从源码可直接确认的测试关注面

下图展示了源码中可直接确认的测试覆盖面及其对应的验证维度：

![D12_02 测试覆盖地图](../diagrams/D12_02_test_coverage_map.svg)

本批给定的源码文件主要能直接证明 FastMCP 的公共接口、扩展缝隙和运行时边界；它们不足以单独证明仓库 `tests/` 目录的真实布局。因此，更稳妥的做法是按“行为面”组织测试，而不是把具体 `tests/...` 路径写成已被源码证实的事实。

| 关注面 | 可直接对照的源码 | 建议验证内容 |
|---|---|---|
| 核心调用路径 | `server/server.py` | `call_tool()` / `read_resource()` / `render_prompt()`、异常翻译、中间件接线 |
| Provider 扩展点 | `server/providers/base.py` | 动态组件来源、transform 链、graceful degradation |
| Middleware 分发 | `server/middleware/middleware.py` | `method` 到 `on_*` hook 的分发与包裹顺序 |
| Lifespan 组合 | `server/lifespan.py` | `@lifespan`、`|` 组合、`ContextManagerLifespan` 适配 |
| 传输层边界 | `server/mixins/transport.py` | `run_http_async()`、`http_app()`、传输创建缝隙 |
| 组件标识规范 | `utilities/components.py` | `name` / `version` / `key` 的规范化规则 |

### 12.2.2 组织测试时的建议

下图将行为面与推荐的测试策略对应起来，便于规划测试覆盖范围：

![D12_05 行为测试映射](../diagrams/D12_05_behavior_test_mapping.svg)

如果后续需要审计仓库自身的 `tests/` 目录，可以再单独补一张“文件级覆盖图”；但仅从本批源码出发，更可靠的是围绕上面的行为边界设计测试，而不是假定某些 `tests/...` 文件一定存在。

## 12.3 测试模式

下图概括了 FastMCP 提供的四种测试模式及其适用场景：

![D12_04 测试模式](../diagrams/D12_04_test_patterns.svg)

### 12.3.1 直接服务器调用测试

FastMCP 最轻量的测试模式是直接调用服务器 API，本地完成验证而无需启动任何传输层：

```python
async def test_tool_call():
    server = FastMCP("test")

    @server.tool
    def add(a: int, b: int) -> int:
        return a + b

    # 直接调用 server.call_tool() 无需启动传输
    result = await server.call_tool("add", {"a": 1, "b": 2})
    assert result.content[0].text == "3"
```

### 12.3.2 直接组件实例化

可以直接创建 Tool/Resource/Prompt 对象进行单元测试：

```python
from fastmcp.tools.tool import Tool

tool = Tool.from_function(my_function, name="test_tool")
result = await tool.run({"param": "value"})
```

### 12.3.3 Context 模拟

使用 `set_context()` 注入测试用 Context：

```python
from fastmcp.server.context import set_context, Context

async def test_with_context():
    server = FastMCP("test")
    ctx = Context(fastmcp=server)
    with set_context(ctx):
        # 在此块内，依赖解析阶段的 CurrentContext() 可解析到 ctx
        ...
```

### 12.3.4 传输层集成测试

当测试目标跨越 transport 边界时，可以直接从 `server.http_app()` 生成 ASGI 应用，再用支持异步请求的测试工具驱动它。相比直接调用 `server.call_tool()`，这种方式更接近真实的 HTTP / MCP 协议路径。

## 12.4 边界条件与校验

### 12.4.1 Lambda 命名要求

FastMCP 只拒绝**未显式命名**的 lambda 函数作为工具：

```python
server.tool(lambda x: x * 2)  # ❌ 不允许
server.tool(lambda x: x * 2, name="double")  # ✅ 允许
```

原因：lambda 的 `__name__` 是 `"<lambda>"`。如果不显式提供 `name`，FastMCP 无法生成稳定的 MCP 工具名称。

### 12.4.2 *args/**kwargs 拒绝

```python
def bad_tool(*args, **kwargs):
    pass

server.tool(bad_tool)  # ❌ 不允许
```

FastMCP 需要明确的参数签名来生成 JSON Schema，`*args` 和 `**kwargs` 无法推断结构。

### 12.4.3 重复工具名处理

当注册同名工具时，FastMCP 的行为取决于版本：
- 同名不同版本：共存，通过 `VersionSpec` 选择
- 同名同版本：`FastMCP` 默认会以 `on_duplicate="warn"` 记录警告并替换；直接实例化 `LocalProvider` 时默认才是 `on_duplicate="error"`
- `dedupe_with_versions()` 在 list 操作中去重

### 12.4.4 exclude_args 验证

```python
@server.tool(exclude_args=["internal_param"])
def my_tool(visible: str, internal_param: str = "default"):
    ...
```

`exclude_args` 中列出的参数不会出现在 JSON Schema 中，但函数签名中不仅必须存在该参数，还必须为其提供默认值，否则校验失败。

### 12.4.5 工具名称验证

`Tool._validate_tool_name()` 使用 MCP SDK 的 `validate_and_warn_tool_name()` 校验工具名称格式（SEP-986）。

### 12.4.6 状态序列化检测

`set_state()` 在 `serializable=True`（默认）模式下会捕获 Pydantic/key_value 序列化错误，并提供明确的错误信息引导使用 `serializable=False`。

## 12.5 扩展点

下图总览了 FastMCP 提供的主要扩展缝隙及其之间的协作关系：

![D12_01 扩展缝隙总览](../diagrams/D12_01_extension_seams.svg)

### 12.5.1 自定义 Provider 子类

Provider 是 FastMCP 的组件源抽象。实现自定义 Provider 只需继承并实现接口：

```python
from fastmcp.server.providers import Provider

class MyProvider(Provider):
    async def _list_tools(self) -> list[Tool]: ...
    async def _get_tool(self, name, version=None) -> Tool | None: ...
    async def _list_resources(self) -> list[Resource]: ...
    # ... 其他 _list_*/_get_* 方法
```

Provider 通过 `server.add_provider()` 注册。注意 `server.mount()` 是用于挂载子 FastMCP 服务器的，不能用于注册裸 Provider。

### 12.5.2 自定义 Tool 子类

继承 `Tool` 并实现 `run()` 方法：

```python
class DatabaseTool(Tool):
    connection_string: str

    async def run(self, arguments: dict) -> ToolResult:
        # 自定义执行逻辑
        ...
```

`_run()` 方法自动提供后台任务路由能力。

### 12.5.3 中间件（Middleware）

中间件在请求处理链中插入自定义逻辑：

```python
from fastmcp.server.middleware import Middleware

class LoggingMiddleware(Middleware):
    async def on_call_tool(self, context, call_next):
        print(f"Calling tool: {context.message}")
        result = await call_next(context)
        print(f"Tool result: {result}")
        return result

    async def on_initialize(self, context, call_next):
        # 初始化时设置会话状态
        result = await call_next(context)
        await context.fastmcp_context.set_state("initialized", True)
        return result
```

钩子方法：
- `on_message`：所有消息（最外层）
- `on_request` / `on_notification`：按消息类型分发
- `on_initialize`：客户端初始化
- `on_call_tool`：工具调用
- `on_read_resource`：资源读取
- `on_get_prompt`：提示词获取
- `on_list_tools`：工具列表
- `on_list_resources`：资源列表
- `on_list_resource_templates`：资源模板列表
- `on_list_prompts`：提示词列表

### 12.5.4 Transform

Transform 不只是对组件列表做过滤/修改；它同时参与 `list_*` 和 `get_*` 两类路径：

- `list_*`：以纯函数方式接收组件序列并返回转换后的序列
- `get_*`：通过 `call_next` 中间件链改写名称/URI 解析与返回结果
- `Visibility`：控制组件的可见/隐藏状态
- `Namespace` 等 Transform 还可以改写名称、URI、元数据和查找行为

### 12.5.5 Lifespan 组合

通过 `|` 运算符组合多个 lifespan：

```python
combined = db_lifespan | cache_lifespan | auth_lifespan
server = FastMCP("app", lifespan=combined)
```

也可以通过 `ContextManagerLifespan` 包装已有的 `@asynccontextmanager` 函数。

### 12.5.6 自定义 HTTP 路由

```python
@server.custom_route("/webhook", methods=["POST"])
async def handle_webhook(request: Request) -> Response:
    ...
```

### 12.5.7 EventStore 扩展

为 streamable-http 传输提供自定义事件存储，实现事件恢复与断线后的续传：

```python
app = server.http_app(event_store=MyEventStore(), retry_interval=5000)
```

## 12.6 RAG 扩展示例（非仓库内置能力）

本节不是当前仓库内置的 RAG 模块说明，而是基于现有 FastMCP 原语给出的扩展示例。下面的映射和示例代码用于说明“可以怎样组合这些 API”，不应理解为仓库已经提供了现成的 RAG Provider、索引流程或检索实现。

### 12.6.1 FastMCP 原语在 RAG+MCP 架构中的可能映射

下图展示了 FastMCP 核心原语如何映射到典型的 RAG 架构组件：

![D12_03 RAG MCP 映射](../diagrams/D12_03_rag_mcp_mapping.svg)

| FastMCP 概念 | RAG 架构映射 |
|---|---|
| Resource（资源） | 知识库检索接口 |
| ResourceTemplate | 参数化查询（按 collection、query 检索） |
| Tool | RAG pipeline 中的动作（索引、搜索、生成） |
| Context.read_resource() | 在工具内读取检索结果 |
| Context.sample() | 调用 LLM 进行生成/重排 |
| Middleware | 添加 RAG 日志、监控、缓存 |
| Lifespan | 初始化向量数据库连接、加载嵌入模型 |
| Provider | 多数据源抽象（不同向量库、搜索引擎） |
| State（状态） | 会话级搜索历史、用户偏好缓存 |
| Background Task | 异步索引构建、大规模文档处理 |

### 12.6.2 假设性的 RAG+MCP 工具示例

```python
@server.tool
async def search(query: str, ctx: Context) -> str:
    # 1. 读取配置
    config = ctx.lifespan_context["rag_config"]

    # 2. 检索（通过资源）
    results = await ctx.read_resource(f"vectors://search?q={query}")

    # 3. 重排（通过采样）
    reranked = await ctx.sample(
        f"Rerank these results for query '{query}': {results}"
    )

    # 4. 记录状态
    await ctx.set_state("last_query", query)

    return reranked
```

### 12.6.3 扩展建议

1. **向量数据库 Provider**：实现 Provider 子类，将向量搜索暴露为 MCP 资源
2. **检索中间件**：在 `on_call_tool` 中自动注入相关上下文
3. **索引后台任务**：使用 `task=True` 异步构建索引
4. **多模态资源**：利用 `ResourceContent` 的 MIME 类型支持返回图片、音频等检索结果
