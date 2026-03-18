# 第11章：端到端执行追踪

## 11.1 概述

本章追踪三条核心执行路径，从客户端请求到最终响应，精确标注每一层代码的作用。这些追踪覆盖了 FastMCP 的主要数据流：工具调用、资源读取和后台任务。

## 11.2 追踪1：工具调用（Tool Call）

### 11.2.1 完整调用链

下图展示了工具调用从客户端请求到最终响应的端到端执行路径：

![D11_01 工具调用 E2E](../diagrams/D11_01_tool_call_e2e.svg)

```text
客户端 callTool 请求
  → MCP SDK 解码为 CallToolRequest
  → LowLevelServer._handle_message()
  → MCPOperationsMixin._call_tool_mcp(key, arguments)
    → 提取 version_str 和 task_meta
    → FastMCP.call_tool(name, arguments, version, task_meta)
      → Context.__aenter__() 创建上下文
      → MiddlewareContext 构建
      → _run_middleware(context, call_next)
        → 中间件链（on_call_tool）
        → call_tool(run_middleware=False)
          → get_tool(name, version) 查找工具（内含认证检查：_get_auth_context → run_auth_checks）
          → tool._run(arguments, task_meta)
            → check_background_task() → 如果后台任务，返回 CreateTaskResult
            → tool.run(arguments) → FunctionTool.run()
              → wrapper_fn = without_injected_parameters(self.fn)（基于当前工具函数生成用于校验/执行的包装器）
              → TypeAdapter.validate_python(arguments)（FastMCP 在这里调用 Pydantic 适配器；其内部执行细节不由本仓库源码直接证明）
              → tool.convert_result(raw_value)
                → _convert_to_content() 转换内容块
                → ToolResult(content, structured_content)
      → Context.__aexit__() 清理上下文
  → result.to_mcp_result()
    → list[ContentBlock] | tuple[list[ContentBlock], dict] | CallToolResult
  → MCP SDK 编码为 JSON-RPC 响应
  → 传输层发送到客户端
```

### 11.2.2 关键节点详解

#### (a) _call_tool_mcp：线格式入口

下图展示了 `_call_tool_mcp` 如何将线格式请求适配为内部调用：

![D11_06 call_tool 适配器](../diagrams/D11_06_call_tool_mcp_adapter.svg)

```python
async def _call_tool_mcp(self, key, arguments):
    # 从 request_context 提取元数据（使用 model_dump + dict .get 访问）
    ctx = server._mcp_server.request_context
    meta_dict = ctx.meta.model_dump(exclude_none=True)
    version_str = meta_dict.get("fastmcp", {}).get("version")  # 版本号
    task_meta = TaskMeta(ttl=...)           # 后台任务配置

    result = await server.call_tool(key, arguments, version=version, task_meta=task_meta)

    if isinstance(result, CreateTaskResult):
        return result  # 后台任务直接返回
    return result.to_mcp_result()  # 转换为 SDK 格式
```

#### (b) FunctionTool.run：用户函数执行

`FunctionTool.run()` 是实际执行用户代码的地方：

1. **参数验证**：先通过 `without_injected_parameters(self.fn)` 得到 `wrapper_fn`，再使用 `get_cached_typeadapter(wrapper_fn).validate_python(arguments)` 完成参数验证与调用准备
2. **同步/异步处理**：如果用户函数是同步的，通过 `call_sync_fn_in_threadpool` 在线程池中执行，避免阻塞事件循环
3. **超时控制**：如果设置了 `timeout`，使用 `anyio.fail_after(timeout)` 包裹执行
4. **结果转换**：`convert_result(raw_value)` 处理各种返回类型

#### (c) _convert_to_content：结果标准化

```python
def _convert_to_content(result, serializer=None):
    if result is None: return []
    if not isinstance(result, (list, tuple)):
        return [_convert_to_single_content_block(result, serializer)]
    # 处理混合类型列表...
```

支持的输入类型：
- `ContentBlock`：直接使用
- `Image`：`.to_image_content()`
- `Audio`：`.to_audio_content()`
- `File`：`.to_resource_content()`
- `str`：包装为 `TextContent`
- 其他：通过 `pydantic_core.to_json()` 序列化为文本

#### (d) ToolResult.to_mcp_result：输出格式选择

```python
def to_mcp_result(self):
    if self.meta is not None:
        return CallToolResult(content=..., structuredContent=..., _meta=...)
    if self.structured_content is None:
        return self.content           # list[ContentBlock]
    return self.content, self.structured_content  # tuple
```

SDK 根据返回类型的不同采取不同的序列化策略。

## 11.3 追踪2：资源读取（Resource Read）

### 11.3.1 完整调用链

下图展示了资源读取从 URI 解析到结果返回的端到端执行路径：

![D11_02 资源读取 E2E](../diagrams/D11_02_resource_read_e2e.svg)

```text
客户端 readResource 请求（URI）
  → MCP SDK 解码为 ReadResourceRequest
  → MCPOperationsMixin._read_resource_mcp(uri)
    → 提取 version_str 和 task_meta
    → FastMCP.read_resource(uri, version, task_meta)
      → Context.__aenter__()
      → 中间件链（on_read_resource）
      → read_resource(run_middleware=False)
        → [路径A] get_resource(uri, version) 查找具体资源
          → resource._read(task_meta)
            → check_background_task() → 可能返回 CreateTaskResult
            → resource.read() → FunctionResource.read()
              → 调用包装后的 self.fn()；包装函数内部完成依赖解析并执行底层函数
              → resource.convert_result(raw_value)
                → ResourceResult(raw_value)
        → [路径B] get_resource_template(uri, version) 模板匹配
          → template.matches(uri) → match_uri_template()
            → build_regex(uri_template) 构建正则
            → 匹配路径参数 + 查询参数
          → template._read(uri, params, task_meta)
            → check_background_task() → 可能返回 CreateTaskResult
            → [FunctionResourceTemplate] self.read(arguments=params) 直接调用函数
            → [其他 ResourceTemplate] create_resource(uri, params) → resource.read()
            → template.convert_result(raw_value)
      → Context.__aexit__()
  → result.to_mcp_result(uri)
    → ReadResourceResult(contents=[TextResourceContents | BlobResourceContents])
  → MCP SDK 编码为 JSON-RPC 响应
```

### 11.3.2 关键节点详解

#### (a) 双路径查找策略

FastMCP 先尝试具体资源，再尝试模板。这意味着如果 URI 同时匹配一个具体资源和一个模板，具体资源优先。

#### (b) URI 模板匹配

`match_uri_template()` 实现了 RFC 6570 的子集：

```python
def match_uri_template(uri, uri_template):
    uri_path, _, query_string = uri.partition("?")
    regex = build_regex(uri_template)  # {var} → (?P<var>[^/]+)
    match = regex.match(uri_path)
    params = {k: unquote(v) for k, v in match.groupdict().items()}
    # 提取查询参数 {?var1,var2}
    if query_string:
        for name in extract_query_params(uri_template):
            if name in parsed_query:
                params[name] = parsed_query[name][0]
    return params
```

#### (c) ResourceResult 构建

```python
class ResourceResult(BaseModel):
    contents: list[ResourceContent]
    meta: dict[str, Any] | None

    def to_mcp_result(self, uri):
        mcp_contents = [item.to_mcp_resource_contents(uri) for item in self.contents]
        return ReadResourceResult(contents=mcp_contents, _meta=self.meta)
```

`ResourceContent.to_mcp_resource_contents()` 根据内容类型选择：
- `str` → `TextResourceContents`
- `bytes` → `BlobResourceContents`（base64 编码）

#### (d) 错误处理层次

下图展示了异常从用户函数到客户端响应的分层传播机制：

![D11_04 错误层次](../diagrams/D11_04_error_hierarchy.svg)

```text
用户函数异常
  → FastMCPError → 直接传播
  → McpError → `read_resource` / `render_prompt` 直接传播；`call_tool` 中若异常来自 `tool._run()` 内部，通常会被包装为 `ToolError`，但若中间件在更早阶段抛出 `McpError`，也可能直接上浮
  → httpx.HTTPStatusError (429) → ResourceError("Rate limited...")
  → httpx.TimeoutException → ResourceError("Upstream request timed out...")
  → 其他异常 → 根据 _mask_error_details 决定是否暴露详情
```

## 11.4 追踪3：后台任务（Background Task）

### 11.4.1 完整调用链

下图展示了后台任务从提交到 Docket Worker 异步执行再到客户端轮询的完整流程：

![D11_03 后台任务 E2E](../diagrams/D11_03_background_task_e2e.svg)

```text
客户端 callTool 请求（带 task metadata）
  → _call_tool_mcp 提取 task_meta
  → FastMCP.call_tool(task_meta=TaskMeta(...))
    → 中间件链（on_call_tool）
    → tool._run(arguments, task_meta)
      → check_background_task(component, task_type, arguments, task_meta)
        → 检查 task_config.mode ("optional" | "required")
        → 获取 Docket 实例（_current_docket ContextVar）
        → register_task_session(session_id, session) 注册会话
        → 保存 access_token 快照到 Docket 后端（默认 `memory://`，也可为 Redis / Valkey）
        → submit_to_docket(task_type, key, component, arguments, task_meta)
          → component.add_to_docket(docket, arguments, task_key=...)
            → 基础 `Tool` / `Prompt` / `ResourceTemplate` 实现会把参数字典作为单个参数传给 Docket；`FunctionTool` / `FunctionPrompt` / `FunctionResourceTemplate` 的覆写实现才会展开为 `**arguments` / `**params`；`Resource` 路径则不传参数
        → 返回 `CreateTaskResult(task=Task(taskId=server_generated_task_id, status="working", ...))`
  → _call_tool_mcp 检测 CreateTaskResult，直接返回
  → 客户端从 `CreateTaskResult.task.taskId` 读取任务 ID

--- 异步执行（Docket Worker）---

  Docket Worker 拉取任务
    → 执行注册到 Docket 的底层可调用对象（对 `FunctionTool` 来说是 `self.fn`，而不是 `tool.run()`）
    → _CurrentContext.__aenter__() 检测 Docket execution 上下文
      → get_task_context() 从 execution.key 解析 session_id, task_id
      → get_task_session() 获取会话弱引用
      → 创建 Context(task_id=task_id)
      → _restore_task_access_token() 从 Docket 后端恢复 token
    → resolve_dependencies() DI 解析
    → 用户函数执行
      → ctx.report_progress() → Docket execution.progress → 任务后端
      → ctx.elicit() → _elicit_for_task() → task status "input_required"
    → 结果存储到 Docket 后端
    → 任务状态通知

--- 客户端轮询 ---

  客户端使用 CreateTaskResult 返回的服务器生成 task_id 轮询
    → `tasks/get(task_id)` 获取任务状态
    → 任务完成后调用 `tasks/result(task_id)` 获取实际结果
    → `tasks_result_handler` 将 Docket 原始结果转换为 MCP 结果类型
```

### 11.4.2 关键节点详解

#### (a) check_background_task 决策逻辑

```python
async def check_background_task(component, task_type, arguments, task_meta):
    # 1. mode="required" 但没有 task_meta → 抛出 McpError
    if component.task_config.mode == "required" and not task_meta:
        raise McpError(...)
    # 2. mode="forbidden" 但有 task_meta → 抛出 McpError
    if not component.task_config.supports_tasks() and task_meta:
        raise McpError(...)
    # 3. 无 task_meta → 前台执行
    if not task_meta:
        return None
    # 4. 提交到 Docket
    return await submit_to_docket(task_type, fn_key, component, arguments, task_meta)
```

#### (b) 任务键格式

```json
{session_id}:{server_generated_task_id}:{task_type}:{component_identifier(URI编码)}
```

这里的 `component_identifier` 使用 MCP 层看到的完整组件 key（通常来自 `task_meta.fn_key`，否则回退到 `component.key`），而不是裸名称。

例如：
- 简单工具：`session123:task456:tool:tool%3Amy_tool%40` （`component_identifier` = `"tool:my_tool@"`）
- 带版本的工具：`session123:task456:tool:tool%3Amy_tool%40v1` （`component_identifier` = `"tool:my_tool@v1"`，冒号和 `@` 被 URI 编码）
- 资源 URI：`session123:task456:resource:resource%3Afile%3A%2F%2Fdata.txt%40` （`component_identifier` = `"resource:file://data.txt@"`）

`component_identifier` 通过 `quote(safe="")` 编码，`parse_task_key` 使用 `split(":", 3)` 只拆分前三个冒号，第四段整体作为编码后的标识，再通过 `unquote()` 还原。

#### (c) access token 快照

提交任务时，当前的 `AccessToken` 被序列化到 Docket 后端：
```python
token_key = docket.key(f"fastmcp:task:{session_id}:{server_task_id}:access_token")
# JSON 序列化存储，worker 启动时经 _CurrentContext 恢复为任务上下文中的 token 快照
```

#### (d) 后台 elicitation

当后台任务需要用户输入时：
1. 设置任务状态为 `"input_required"`
2. 发送 elicitation 请求到客户端
3. 暂停任务执行，等待 `tasks/sendInput`
4. 客户端响应后恢复执行

#### (e) 进度桥接

前台使用 MCP `send_progress_notification`，后台使用 Docket 的 progress API。`ctx.report_progress()` 自动选择实现：

```python
async def report_progress(self, progress, total=None, message=None):
    if progress_token is not None:
        # 前台：MCP progress notification
        await self.session.send_progress_notification(...)
    else:
        # 后台：Docket progress backend
        await execution.progress.increment(delta)
```

## 11.5 跨追踪共性

### 11.5.1 中间件穿透模式

三种操作都使用相同的中间件模式：

```python
async with Context(fastmcp=self) as ctx:
    if run_middleware:
        mw_context = MiddlewareContext(message=..., method=..., fastmcp_context=ctx)
        return await self._run_middleware(mw_context, lambda ctx: self.xxx(run_middleware=False))
    # 核心逻辑...
```

`run_middleware=False` 防止中间件重入。

### 11.5.2 版本解析一致性

所有操作都通过 `ctx.meta.model_dump(exclude_none=True).get("fastmcp", {}).get("version")` 提取版本号，转换为 `VersionSpec(eq=version_str)`。

### 11.5.3 错误分类

下图总结了各类异常在不同操作路径中的翻译规则：

![D11_05 错误翻译](../diagrams/D11_05_error_translation.svg)

| 异常类型 | 处理方式 |
|---|---|
| `FastMCPError` | 直接传播 |
| `McpError` | `read_resource` / `render_prompt` 直接传播；`call_tool` 中 `tool._run()` 内抛出的 `McpError` 通常会被包装为 `ToolError`，但中间件提前抛出的 `McpError` 可直接上浮 |
| `DisabledError`（工具/提示词） | 转为 `NotFoundError`（隐藏禁用状态） |
| `DisabledError`（资源） | 转为 `McpError(code=-32002)`（资源走不同错误码） |
| `ValidationError` | 直接传播（参数校验错误） |
| HTTP 429 | 转为 `ToolError/ResourceError("Rate limited...")` |
| HTTP Timeout | 转为 `ToolError/ResourceError("Upstream timeout...")` |
| 其他 | 受 `_mask_error_details` 控制 |
