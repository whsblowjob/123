# 第9章：上下文、生命周期与注入

## 9.1 概述

本章解析 FastMCP 三大运行时基础设施：**Context**（请求上下文）、**Lifespan**（服务器生命周期）和 **Dependency Injection**（依赖注入）。这三者协同工作，使得用户函数（tool/resource/prompt）能够在不显式传递依赖的情况下获取日志、状态、会话等服务能力。

## 9.2 Context 对象

### 9.2.1 数据结构

`Context`（`server/context.py`）不是 Pydantic BaseModel，而是一个普通类（plain class），核心字段：

```python
class Context:
    _fastmcp: weakref.ref[FastMCP]   # 弱引用，避免循环引用
    _session: ServerSession | None    # MCP 会话对象
    _task_id: str | None              # 后台任务 ID（Docket）
    _origin_request_id: str | None    # 原始请求 ID
    _request_state: dict[str, Any]    # 请求级非序列化状态
    _tokens: list[Token]              # ContextVar 重置令牌栈
```

**弱引用设计**：`_fastmcp` 使用 `weakref.ref` 而非直接引用，防止 `Context → FastMCP → LowLevelServer → Context` 形成引用环导致内存泄漏。访问时通过 `self.fastmcp` 属性解引用并检查存活性。

下图展示了 Context 在请求处理中的注入流程：

![D09_01 Context 注入流程](../diagrams/D09_01_context_injection_flow.svg)

### 9.2.2 上下文管理器协议

Context 实现了 `__aenter__` / `__aexit__`，进入时：

1. **继承父上下文的请求状态**：如果 `_current_context` 已有值（例如中间件创建了外层 Context），新 Context 共享同一个 `_request_state` 字典
2. **设置 `_current_context` ContextVar**：压入 token 栈
3. **设置 `_current_server` ContextVar**：注入弱引用供 DI 系统使用
4. **设置 Docket/Worker ContextVar**：如果 pydocket 可用且服务器有相应实例
5. **无 Docket 时创建 `SharedContext`**：为 `Shared()` 依赖提供上下文

退出时按相反顺序重置所有 ContextVar token。

下图展示了 Context 在嵌套场景（中间件 → handler）中的分支与状态继承：

![D09_05 Context 分支](../diagrams/D09_05_context_branching.svg)

### 9.2.3 ContextVar 全局变量

```python
_current_context: ContextVar[Context | None]       # 当前活跃的 Context
_current_transport: ContextVar[TransportType | None] # "stdio" | "sse" | "streamable-http"
```

`set_context()` 是一个上下文管理器，用于手动注入 Context（主要在测试中使用）：

```python
@contextmanager
def set_context(context: Context) -> Generator[Context, None, None]:
    token = _current_context.set(context)
    try:
        yield context
    finally:
        _current_context.reset(token)
```

### 9.2.4 日志能力

Context 提供四个日志级别方法：`debug()`, `info()`, `warning()`, `error()`。每次调用会：
1. 通过 `to_client_logger` 记录到服务端日志（被 `_clamp_logger` 钳制到 DEBUG 级别）
2. 通过 `session.send_log_message()` 发送 MCP `LoggingLevel` 通知到客户端

### 9.2.5 进度报告

`report_progress()` 根据执行模式自动选择实现：
- **前台模式**：检查 `request_context.meta.progressToken`，如有则发送 MCP progress notification
- **后台任务模式**：通过 Docket 的 `execution.progress` API 更新任务后端中的进度（默认可为 `memory://`，也可为 Redis / Valkey）

### 9.2.6 状态管理

#### 会话级状态（serializable=True，默认）

通过 `FastMCP._state_store`（`PydanticAdapter` 包装 `MemoryStore` 或 `AsyncKeyValue`）持久化。键值前缀为 `{session_id}:{key}`，TTL 默认 86400 秒。

```python
def _make_state_key(self, key: str) -> str:
    return f"{self.session_id}:{key}"
```

#### 请求级状态（serializable=False）

存储在 `_request_state` 字典中（内存），生命周期仅限当前请求。适用于 HTTP 客户端、数据库连接等不可序列化对象。

#### 查找优先级

`get_state()` 先查 `_request_state`，再查 `_state_store`。这允许请求级状态"遮蔽"会话级状态。

### 9.2.7 会话可见性控制

Context 提供 `enable_components()` / `disable_components()` / `reset_visibility()` 方法，可在运行时动态控制特定会话中组件的可见性。这些方法委托给 `transforms/visibility.py`，通过 Visibility Transform 实现规则累积语义。

### 9.2.8 其他能力

- `read_resource(uri)`: 从服务器读取资源
- `list_resources()` / `list_prompts()`: 带分页的列表查询
- `sample()` / `sample_step()`: LLM 采样
- `elicit()`: 向用户请求结构化输入（前台直连，后台通过 task 中继）
- `lifespan_context`: 访问 lifespan 上下文字典

## 9.3 Lifespan 系统

### 9.3.1 核心类型

`server/lifespan.py` 定义了可组合的生命周期管理：

| 类 | 用途 |
|---|---|
| `Lifespan` | 包装异步生成器函数，`yield` 前为启动逻辑，`yield` 后为关闭逻辑 |
| `ContextManagerLifespan` | 包装已经被 `@asynccontextmanager` 装饰的函数 |
| `ComposedLifespan` | 两个 Lifespan 的组合，通过 `|` 运算符创建 |

### 9.3.2 @lifespan 装饰器

```python
@lifespan
async def db_lifespan(server):
    conn = await connect_db()
    yield {"db": conn}       # yield 的字典成为 lifespan context
    await conn.close()       # 清理逻辑
```

`lifespan()` 函数简单地返回 `Lifespan(fn)`。

### 9.3.3 组合机制

`Lifespan.__or__()` 创建 `ComposedLifespan`：
- 类型检查：`other` 必须是 `Lifespan` 实例，否则抛出 `TypeError`
- 执行顺序：左侧先进入，右侧后进入；退出时反序（由 `async with` 块的标准语义保证）
- 结果合并：两个 lifespan 的 yield 字典通过 `{**left_result, **right_result}` 浅合并

```python
# 支持链式组合
combined = db_lifespan | cache_lifespan | auth_lifespan
```

下图展示了多个 Lifespan 的组合与执行顺序：

![D09_02 Lifespan 组合](../diagrams/D09_02_lifespan_composition.svg)

### 9.3.4 _lifespan_proxy

`FastMCP.__init__` 中创建的 `_lifespan_proxy` 是传递给 `LowLevelServer` 的桥梁。默认 lifespan 下它直接返回空字典；如果配置了自定义 lifespan，它只会返回外层 `_lifespan_manager()` 已经收集好的结果，而不会自己重复初始化。若此时 `_lifespan_result` 尚未设置，proxy 会抛出运行时错误，提示服务器没有在支持 lifespan 的方式下进入上下文。

### 9.3.5 _lifespan_manager

`LifespanMixin._lifespan_manager()`（在 `server/mixins/lifespan.py` 中）执行实际的初始化序列：
1. 进入用户定义的 lifespan（如果有的话）
2. 初始化 Docket 基础设施（如果有 task-enabled 组件）
3. 存储 lifespan result 供 `_lifespan_proxy` 返回
4. 初始化 Provider lifespan

下图对比了 Lifespan 作用域与请求作用域的生命周期差异：

![D09_06 Lifespan vs 请求](../diagrams/D09_06_lifespan_vs_request.svg)

## 9.4 依赖注入系统

### 9.4.1 设计哲学

FastMCP 的 DI 基于 `uncalled-for` 库，统一了两种注入模式：
1. **类型标注注入**（旧式）：`ctx: Context` → 自动注入当前 Context
2. **Depends 注入**（新式）：`docket: Docket = CurrentDocket()` → 通过 DI 引擎解析

`transform_context_annotations()` 将模式 1 转换为模式 2，统一到单一解析路径。

下图展示了签名转换的具体过程：

![D09_07 签名转换](../diagrams/D09_07_transform_context_signature.svg)

### 9.4.2 transform_context_annotations()

注册工具时调用，扫描函数签名：

1. 获取类型提示（`get_type_hints`）
2. 查找所有类型为 `Context` 的参数
3. 如果参数没有 `Dependency` 类型的默认值，替换为 `CurrentContext()`
4. 如果参数默认值为 `None`，替换为 `OptionalCurrentContext()`
5. 重新排列 `POSITIONAL_OR_KEYWORD` 参数（无默认值的在前，有默认值的在后）
6. 更新函数的 `__signature__`，清除签名缓存

### 9.4.3 without_injected_parameters()

用于 JSON Schema 生成和参数验证（Pydantic TypeAdapter）：

1. 识别 Context 参数和 Dependency 参数
2. 创建新签名，排除这些参数
3. 如果存在注入参数，则返回通过 `resolve_dependencies()` 解析依赖的异步 wrapper；如果不存在注入参数，则直接返回原函数

此函数被 `@lru_cache(maxsize=5000)` 缓存。

下图展示了 `without_injected_parameters()` 的参数过滤逻辑：

![D09_04 参数过滤](../diagrams/D09_04_without_injected_params.svg)

### 9.4.4 依赖工厂

| 工厂函数 | 内部类 | 解析来源 |
|---|---|---|
| `CurrentContext()` | `_CurrentContext` | `_current_context` ContextVar 或 Docket worker 创建 |
| `OptionalCurrentContext()` | `_OptionalCurrentContext` | 同上，无上下文时返回 None |
| `CurrentFastMCP()` | `_CurrentFastMCP` | `_current_server` ContextVar |
| `CurrentDocket()` | `_CurrentDocket` | `_current_docket` ContextVar（需 tasks extra 且 Docket 已初始化） |
| `CurrentWorker()` | `_CurrentWorker` | `_current_worker` ContextVar（需 tasks extra 且 Worker 已初始化） |
| `CurrentRequest()` | `_CurrentRequest` | 优先 MCP SDK `request_ctx`，其次 `_current_http_request` |
| `CurrentHeaders()` | `_CurrentHeaders` | 从 HTTP Request 提取经过白名单/排除规则处理后的 headers；`CurrentHeaders()` 会显式包含 `authorization` |
| `CurrentAccessToken()` | `_CurrentAccessToken` | 多层回退：HTTP scope → SDK context → 后台任务 access token 快照 |
| `TokenClaim(name)` | `_TokenClaim` | 从 AccessToken 提取指定 claim |

每个工厂函数返回 `cast(Type, _InternalDependency())`，利用 `uncalled-for` 的 `Dependency` 基类实现 `__aenter__` / `__aexit__`。

### 9.4.5 _CurrentContext 的后台任务支持

在 Docket worker 中运行时，`_CurrentContext.__aenter__()` 会：
1. 检测 `_current_context` 无值
2. 通过 `get_task_context()` 从 Docket execution 获取 task_id 和 session_id
3. 从注册表获取 session（`get_task_session`）
4. 创建带 `task_id` 的 Context
5. 从 Docket 任务后端恢复 access token 快照

### 9.4.6 resolve_dependencies()

解析引擎的入口：

```python
@asynccontextmanager
async def resolve_dependencies(fn, arguments):
    # 1. 过滤掉用户参数中与依赖同名的键（安全措施）
    dependency_params = get_dependency_parameters(fn)
    user_args = {k: v for k, v in arguments.items() if k not in dependency_params}

    # 2. 进入 DI 解析上下文
    async with _resolve_fastmcp_dependencies(fn, user_args) as resolved:
        yield resolved
```

`_resolve_fastmcp_dependencies` 使用 `uncalled-for` 的 `_Depends.cache` 和 `_Depends.stack` ContextVar 管理解析缓存和 AsyncExitStack。

下图展示了 DI 解析的完整流程：

![D09_03 DI 解析流程](../diagrams/D09_03_di_resolution.svg)

### 9.4.7 Progress 依赖

`Progress` 是一个特殊的依赖，在三种模式下工作：
1. **Docket worker 中**：使用 `DocketProgress`（通过 Docket 任务后端可观察）
2. **服务器中有 Docket 但非 worker**：使用 `InMemoryProgress`
3. **无 Docket**：使用 `InMemoryProgress`

`InMemoryProgress` 提供 `current`, `total`, `message` 属性和 `set_total()`, `increment()`, `set_message()` 方法。

## 9.5 三者协作流程

典型的 tool 调用中，三者的协作时序：

1. **启动阶段**：`_lifespan_manager()` 执行用户 Lifespan，初始化 Docket，存储 lifespan context
2. **请求到达**：MCP SDK 收到 `callTool` 请求
3. **Context 创建**：`FastMCP.call_tool()` 内 `async with Context(fastmcp=self) as ctx` 创建并激活 Context
4. **DI 解析**：`FunctionTool.run()` 调用用户函数时，`without_injected_parameters` 返回的 wrapper 内部调用 `resolve_dependencies()`，解析 `CurrentContext()` 等依赖
5. **用户函数执行**：拿到注入的 `ctx`、`docket` 等参数后执行业务逻辑
6. **Context 退出**：`__aexit__` 清理 ContextVar

## 9.6 关键设计决策

1. **ContextVar 而非线程局部**：支持异步并发，每个协程有独立的上下文链
2. **token 栈**：Context 支持嵌套（中间件 → handler），通过 `_tokens` 列表管理
3. **请求状态继承**：子 Context 共享父 Context 的 `_request_state`，中间件设置的状态在 handler 中可见
4. **安全过滤**：`resolve_dependencies()` 剥离用户参数中与依赖参数同名的键，防止注入覆盖
5. **签名缓存清除**：`_clear_signature_caches()` 在修改签名后清除 `uncalled-for` 的内部缓存

下图展示了依赖解析过程中的安全过滤机制：

![D09_08 依赖解析安全](../diagrams/D09_08_resolve_dependencies_security.svg)
