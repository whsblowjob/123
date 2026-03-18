# 第02节 · 仓库地图 (Repository Map)

## 2.1 顶层结构

```text
src/fastmcp/
├── __init__.py          # 包入口：导出 FastMCP, Context; 懒加载 Client, FastMCPApp
├── decorators.py        # 共享装饰器工具：get_fastmcp_meta(), HasFastMCPMeta 协议
├── dependencies.py      # DI 重导出：从 uncalled-for 和 server/dependencies.py 聚合
├── exceptions.py        # 异常层次：FastMCPError, ToolError, ResourceError, NotFoundError 等
├── settings.py          # Settings(BaseSettings)：全局配置，环境变量 FASTMCP_* 前缀
├── mcp_config.py        # MCPConfig：MCP 服务器配置文件解析
├── telemetry.py         # 顶层遥测工具
├── py.typed             # PEP 561 类型标记
│
├── server/              # 服务端核心
├── tools/               # Tool 组件
├── resources/           # Resource 组件
├── prompts/             # Prompt 组件
├── utilities/           # 工具库
├── client/              # 客户端
├── cli/                 # 命令行接口
├── contrib/             # 社区贡献模块
└── experimental/        # 实验性功能
```

上面的顶层结构也可以从目录树图快速把握：

![D02_01 目录结构树](../diagrams/D02_01_directory_tree.svg)

## 2.2 server/ — 服务端核心

```text
server/
├── __init__.py          # 子包初始化
├── server.py            # FastMCP 主类定义，包含 __init__（先创建并注册 _local_provider）, 装饰器委托, 组件管理
├── context.py           # Context 类：请求上下文, 会话状态, 采样, 引导
├── low_level.py         # LowLevelServer：继承 mcp.server.lowlevel.server.Server；同文件还定义 MiddlewareServerSession
├── lifespan.py          # 可组合 lifespan 装饰器与包装器（Lifespan / ComposedLifespan / lifespan）
├── app.py               # FastMCPApp：可组合 MCP 应用 Provider（入口工具、后端工具、global key）
├── apps.py              # AppConfig, UI 扩展相关
├── http.py              # HTTP 传输实现细节
├── proxy.py             # 已弃用的兼容转发层；实际代理实现位于 server/providers/proxy.py
├── dependencies.py      # 服务端 DI 标记：CurrentContext, CurrentFastMCP, get_access_token 等
├── elicitation.py       # Elicitation（向用户请求输入）处理
├── event_store.py       # 事件存储
├── telemetry.py         # 服务端遥测 (server_span)
│
├── mixins/              # FastMCP 的 Mixin 类
│   ├── __init__.py      # 导出 LifespanMixin, MCPOperationsMixin, TransportMixin
│   ├── lifespan.py      # LifespanMixin：用户 lifespan 编排、Docket 初始化、任务协议处理
│   ├── mcp_operations.py# MCPOperationsMixin：_list_tools_mcp, _call_tool_mcp 等 MCP 操作
│   └── transport.py     # TransportMixin：run(), run_http_async(), http_app() 等传输方法
│
├── providers/           # Provider 体系
│   ├── __init__.py      # 导出 Provider, LocalProvider, AggregateProvider
│   ├── base.py          # Provider 基类：_list_tools, _get_tool 等可覆盖方法（有默认实现）
│   ├── aggregate.py     # AggregateProvider：聚合多 Provider, 并行查询, 版本选择
│   ├── local_provider/  # 本地 Provider
│   │   ├── __init__.py
│   │   ├── local_provider.py  # LocalProvider 类：混入装饰器 Mixin，维护统一的 _components 字典
│   │   └── decorators/        # 装饰器 Mixin：ToolDecoratorMixin, ResourceDecoratorMixin, PromptDecoratorMixin
│   ├── fastmcp_provider.py   # FastMCPProvider：将另一个 FastMCP 实例作为 Provider
│   ├── proxy.py         # ProxyProvider / FastMCPProxy：代理远程 MCP 服务
│   ├── wrapped_provider.py   # _WrappedProvider：带 Transform 包装的内部 Provider
│   ├── filesystem.py    # FileSystemProvider：扫描文件系统并发现/注册 Tool、Resource、Template、Prompt
│   ├── filesystem_discovery.py # 文件系统发现
│   ├── openapi/         # OpenAPI Provider
│   │   ├── __init__.py
│   │   ├── provider.py  # OpenAPIProvider：从 OpenAPI spec 生成 Tool
│   │   ├── components.py# OpenAPI 组件解析
│   │   ├── routing.py   # 路由映射
│   │   └── README.md
│   └── skills/          # Skills Provider
│
├── middleware/           # 中间件链
│   ├── __init__.py      # 导出 Middleware, MiddlewareContext
│   ├── middleware.py     # Middleware 基类和 MiddlewareContext
│   ├── authorization.py # 授权中间件
│   ├── caching.py       # 缓存中间件
│   ├── dereference.py   # Schema 解引用中间件
│   ├── error_handling.py# 错误处理中间件
│   ├── logging.py       # 日志中间件
│   ├── ping.py          # Ping 中间件
│   ├── rate_limiting.py # 速率限制中间件
│   ├── response_limiting.py # 响应大小限制
│   ├── timing.py        # 计时中间件
│   └── tool_injection.py# 工具注入中间件
│
├── auth/                # 认证授权
│   ├── __init__.py      # 导出 AuthProvider, AuthCheck, AuthContext
│   ├── auth.py          # AuthProvider 基类
│   ├── authorization.py # AuthCheck 定义
│   ├── middleware.py     # 认证中间件
│   ├── jwt_issuer.py    # JWT 签发
│   ├── oidc_proxy.py    # OIDC 代理
│   ├── cimd.py          # CIMD 认证
│   ├── redirect_validation.py # 重定向验证
│   ├── ssrf.py          # SSRF 防护
│   ├── handlers/        # 认证处理器
│   ├── oauth_proxy/     # OAuth 代理
│   └── providers/       # 认证 Provider（GitHub, Google 等）
│
├── tasks/               # 后台任务系统 (需 fastmcp[tasks]；安装的是 pydocket，运行时模块名为 docket)
│   ├── __init__.py
│   ├── config.py        # TaskConfig, TaskMeta
│   ├── capabilities.py  # 任务能力声明
│   ├── handlers.py      # 任务处理器
│   ├── keys.py          # 任务键管理
│   ├── notifications.py # 任务通知
│   ├── requests.py      # 任务请求
│   ├── routing.py       # 任务路由
│   ├── subscriptions.py # 任务订阅
│   └── elicitation.py   # 任务引导
│
├── transforms/          # 组件变换
│   ├── __init__.py      # 导出 Transform, ToolTransform, Namespace 等
│   ├── namespace.py     # Namespace 变换：给组件名添加前缀
│   ├── tool_transform.py# ToolTransform：参数重命名/移除/注入等
│   ├── visibility.py    # 可见性控制：enable/disable 组件
│   ├── catalog.py       # Catalog 变换
│   ├── prompts_as_tools.py  # 将 Prompt 转为 Tool
│   ├── resources_as_tools.py# 将 Resource 转为 Tool
│   ├── version_filter.py    # 版本过滤
│   └── search/          # 搜索变换
│
├── sampling/            # 采样相关
└── openapi/             # 服务端 OpenAPI 相关
```

## 2.3 tools/ — Tool 组件

```text
tools/
├── __init__.py          # 导出 Tool, FunctionTool
├── tool.py              # Tool 基类：继承 FastMCPComponent（间接继承 Pydantic BaseModel）
│                        #   定义 run() 虚方法（raises NotImplementedError）, to_mcp_tool() 协议转换
│                        #   ToolResult 类（BaseModel）, ToolResultSerializerType 类型别名
├── function_tool.py     # FunctionTool：包装 Python callable
│                        #   @tool 独立装饰器, ToolMeta 数据类
│                        #   ParsedFunction 驱动的 schema 生成
│                        #   run() 实现：DI 注入 → 调用函数 → 序列化结果
├── function_parsing.py  # ParsedFunction：函数签名解析
│                        #   使用 Pydantic TypeAdapter 生成 JSON Schema
│                        #   处理 Annotated, Field, 默认值；并拒绝 Tool 的 *args/**kwargs
│                        #   compress_schema() 优化 schema 输出
└── tool_transform.py    # ToolTransformConfig, TransformedTool
                         #   参数级变换：重命名、移除、默认值注入
```

## 2.4 resources/ — Resource 组件

```text
resources/
├── __init__.py          # 导出 Resource, FunctionResource, ResourceTemplate
├── resource.py          # Resource 基类：继承 FastMCPComponent + BaseModel
│                        #   URI 标识, mime_type, read() 方法
│                        #   ResourceContent 包装器, ResourceResult 类型
├── function_resource.py # FunctionResource：包装 callable 为 Resource
│                        #   @resource 独立装饰器, ResourceMeta
├── template.py          # ResourceTemplate：URI 模板（如 "file://{path}"）
│                        #   参数从 URI 模板提取, 支持通配符
└── types.py             # 具体资源子类: TextResource, BinaryResource, FileResource, HttpResource, DirectoryResource
```

## 2.5 prompts/ — Prompt 组件

```text
prompts/
├── __init__.py          # 导出 Prompt, FunctionPrompt
├── prompt.py            # Prompt 基类：继承 FastMCPComponent + BaseModel
│                        #   render() 方法, Message 包装器
│                        #   PromptResult：独立 Pydantic BaseModel（messages/description/meta），
│                        #   通过 to_mcp_prompt_result() 转换为 GetPromptResult
└── function_prompt.py   # FunctionPrompt：包装 callable 为 Prompt
                         #   @prompt 独立装饰器, PromptMeta
```

## 2.6 utilities/ — 工具库

```text
utilities/
├── __init__.py
├── json_schema.py       # compress_schema()：Schema 压缩/简化
├── json_schema_type.py  # JSON Schema 类型映射
├── types.py             # FastMCPBaseModel, Image, Audio, File 类型, NotSet 哨兵
│                        #   get_cached_typeadapter(): TypeAdapter 缓存
├── logging.py           # get_logger(), configure_logging(): 基于 rich 的日志
├── async_utils.py       # gather(), call_sync_fn_in_threadpool(), is_coroutine_function()
├── components.py        # FastMCPComponent：所有组件的公共基类 (name, version, tags, icons)
├── versions.py          # VersionSpec, version_sort_key: 版本比较
├── pagination.py        # 分页工具
├── timeout.py           # 超时工具
├── http.py              # HTTP 工具
├── auth.py              # 认证工具
├── cli.py               # CLI 工具
├── inspect.py           # 反射工具
├── lifespan.py          # 生命周期工具
├── skills.py            # Skills 工具
├── tests.py             # 测试工具
├── ui.py                # UI 工具
├── version_check.py     # 版本检查
├── exceptions.py        # 工具异常
├── mcp_server_config/   # MCP 服务器配置解析
└── openapi/             # OpenAPI 工具
```

## 2.7 client/ — 客户端

```text
client/
├── __init__.py          # 导出 Client
├── client.py            # Client 主类：连接 MCP 服务器, 调用工具/资源/提示
├── elicitation.py       # 客户端引导处理
├── logging.py           # 客户端日志
├── messages.py          # 消息类型
├── oauth_callback.py    # OAuth 回调处理
├── progress.py          # 进度跟踪
├── roots.py             # Roots 管理
├── tasks.py             # 客户端任务
├── telemetry.py         # 客户端遥测
├── auth/                # 客户端认证
├── mixins/              # 客户端 Mixin
├── sampling/            # 客户端采样
└── transports/          # 客户端传输层
                         #   stdio, SSE, Streamable HTTP, in-memory 等
```

## 2.8 cli/ — 命令行接口

```text
cli/
├── __init__.py
├── __main__.py          # python -m fastmcp 入口
├── cli.py               # 主 CLI 定义 (Cyclopts)
├── run.py               # fastmcp run 命令
├── client.py            # fastmcp client 命令
├── auth.py              # fastmcp auth 命令
├── discovery.py         # 服务发现
├── generate.py          # 代码生成
├── tasks.py             # fastmcp tasks 命令
├── cimd.py              # CIMD 相关
└── install/             # 安装脚本
```

## 2.9 contrib/ — 社区贡献

```text
contrib/
├── README.md
├── bulk_tool_caller/    # 批量工具调用
├── component_manager/   # 组件管理器
└── mcp_mixin/           # MCP Mixin 模式
```

## 2.10 experimental/ — 实验性功能

```text
experimental/
├── __init__.py
├── sampling/            # 实验性采样
├── server/              # 实验性服务端功能
├── transforms/          # 实验性变换
└── utilities/           # 实验性工具
```

## 2.11 关键模块间依赖关系

详见下图：

![D02_02 模块依赖图](../diagrams/D02_02_module_dependencies.svg)

主要依赖方向：

- `server/server.py` → `tools/`, `resources/`, `prompts/`（导入组件类型）
- `server/server.py` → `server/providers/`（导入 Provider 体系）
- `server/server.py` → `server/mixins/`（继承 Mixin）
- `server/server.py` → `server/low_level.py`（创建底层服务器）
- `tools/function_tool.py` → `tools/function_parsing.py`（函数解析）
- `tools/function_parsing.py` → `utilities/json_schema.py`（Schema 压缩）
- `server/context.py` → `server/server.py`（反向引用 FastMCP 类型）
- `server/providers/local_provider/` → `tools/`, `resources/`, `prompts/`（存储组件）
- `__init__.py` → `server/server.py`, `server/context.py`（直接导入）
- `__init__.py` -lazily→ `client/`（延迟导入）

## 2.12 图表索引

| 图表 ID | 标题 | 说明 |
|---------|------|------|
| D02_01 | 目录结构树 | src/fastmcp 核心目录结构示意 |
| D02_02 | 模块依赖图 | 关键模块间的 import 关系 |
