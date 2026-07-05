# Agent WebUI 设计方案

本文档说明当前 Agent Runtime 框架下的 WebUI 设计方案。WebUI 的目标不是做一个普通聊天页面，而是把 Agent loop 的结构化运行过程可视化：用户输入进入 session，runtime 生成 goal 和 state，模型输出 judgement，工具执行生成 observation，最终返回 result，并把关键 trace 展示给用户或调试者。

一句话概括：

```text
WebUI 是 Agent Runtime 的操作台：负责会话入口、运行状态反馈、工具调用可视化、用户追问接续和 trace 排查。
```

## 1. 设计目标

WebUI 需要优先满足这些目标：

- 支持同一用户多个 session 并行，且窗口之间状态隔离。
- 支持普通问答、工具调用任务、追问补充和中断恢复。
- 让用户能看懂 Agent 当前是在思考、调用工具、等待输入、完成还是失败。
- 让开发者能查看每轮 step、judgement、tool call、observation、result 和 stop reason。
- 对写入型工具和高风险动作提供明确确认入口。
- 不暴露内部 chain-of-thought、系统 prompt、密钥和完整敏感 trace。

MVP 阶段不追求复杂工作流编排、不做多 Agent 协作视图、不做完整管理后台。先把单 Agent loop 的交互闭环做稳定。

## 2. 用户与使用场景

### 2.1 普通用户

普通用户主要关心：

- 输入任务。
- 看到最终答案。
- 在 Agent 需要补充信息时继续回答。
- 知道工具是否执行成功。
- 对写入或副作用动作进行确认。

典型场景：

```text
用户：帮我查一下今天上海天气，然后记到待办里
Agent：调用 search 查询天气
Agent：调用 todo 创建待办
Agent：返回完成结果
```

### 2.2 开发者或调试者

开发者主要关心：

- 本轮 run 的 step 是否符合预期。
- 模型 judgement 是否正确。
- 工具参数是否符合 schema。
- observation 是否被正确写入 state。
- stop reason 是否合理。
- session 是否隔离。

因此 WebUI 需要提供一个可折叠的运行详情面板，但默认不把调试信息混入用户对话正文。

## 3. 信息架构

WebUI 推荐采用三栏工作台布局：

```text
+------------------+------------------------------+----------------------+
| Session 列表      | 对话与任务主区域              | Runtime 详情面板      |
|                  |                              |                      |
| - 新建会话        | - 消息流                      | - 当前 goal/state     |
| - 会话搜索        | - 工具调用状态卡片             | - steps timeline      |
| - 最近会话        | - 用户输入框                  | - tool observations   |
| - 运行状态标识    | - 确认/追问交互               | - trace / usage       |
+------------------+------------------------------+----------------------+
```

移动端可以退化为单栏：

- 默认展示对话主区域。
- session 列表通过侧边抽屉打开。
- runtime 详情通过顶部按钮或消息中的详情入口打开。

## 4. 核心页面

### 4.1 Agent 工作台

路径建议：

```text
/app
/app/sessions/:sessionId
```

主要区域：

| 区域 | 职责 |
| --- | --- |
| 左侧 session 列表 | 展示同一用户的多个 session，支持新建、切换、删除或归档 |
| 中间消息流 | 展示用户消息、Agent final answer、ask_user 问题、工具调用摘要 |
| 底部输入区 | 输入新任务或回答上一轮追问 |
| 右侧 runtime 面板 | 展示 state、step timeline、tool observation、usage、stop reason |

### 4.2 Session 详情

session 详情不单独做复杂页面，优先作为工作台右侧面板的一部分。

需要展示：

- `sessionId`
- `createdAt`
- `updatedAt`
- 当前 `status`
- `summary`
- `facts`
- `pendingQuestion`
- 最近 turns
- 已完成 runs

### 4.3 Trace 查看

Trace 用于排查，不应默认铺满主对话。

入口：

- 每条 Agent 回复旁的详情按钮。
- runtime 面板中的 `Trace` tab。
- 工具调用卡片中的展开详情。

展示内容：

- `runId`
- step 编号。
- judgement 类型。
- tool name 和参数摘要。
- observation 状态和摘要。
- duration。
- usage。
- stop reason。

默认隐藏：

- 完整模型输出。
- 完整工具输出。
- 内部 prompt。
- chain-of-thought。
- 未脱敏敏感字段。

## 5. 页面状态模型

WebUI 需要把 Runtime result 映射为用户可理解的页面状态。

| Runtime 状态 | UI 状态 | 用户可见表现 |
| --- | --- | --- |
| `idle` | 空闲 | 输入框可用 |
| `running` | 执行中 | 显示运行指示和当前 step |
| `executing_tool` | 工具执行中 | 显示工具调用卡片 |
| `need_user_input` | 等待用户补充 | 输入框聚焦，显示 Agent 的具体问题 |
| `completed` | 已完成 | 显示 final answer |
| `stopped` | 已停止 | 显示停止原因和已完成部分 |
| `failed` | 失败 | 显示错误摘要和 traceId |

前端不应只依赖自然语言文本判断状态，必须使用后端返回的 `status`、`stopReason`、`pendingQuestion`、`usage` 等结构化字段。
缺少外部条件或权限时，后端返回 `status = stopped`、`stopReason = blocked`，前端按 stopped 分支展示。

## 6. 对话主区域设计

### 6.1 消息类型

消息流至少支持这些消息类型：

```ts
type WebMessage =
  | UserMessage
  | AgentAnswerMessage
  | AgentQuestionMessage
  | ToolStatusMessage
  | SystemStatusMessage;
```

| 类型 | 来源 | 用途 |
| --- | --- | --- |
| `user` | 用户输入 | 展示用户原文 |
| `agent_answer` | `completed.answer` | 展示最终答案 |
| `agent_question` | `need_user_input.question` | 展示追问 |
| `tool_status` | `ToolObservation` 摘要 | 展示工具调用进度和结果 |
| `system_status` | Runtime | 展示停止、失败、策略拦截等状态 |

### 6.2 工具调用卡片

工具调用卡片要简洁，不展示原始 JSON。

推荐字段：

- 工具名称：`calculator`、`search`、`todo`
- 状态：执行中、成功、失败、超时、被拒绝
- 参数摘要：例如 `query: 上海 今日 天气`
- 结果摘要：例如 `找到 3 条结果`
- 耗时：例如 `820ms`
- 展开详情入口

写入型工具，例如 `todo`，需要额外标识为写入动作。

### 6.3 追问接续

当后端返回：

```json
{
  "status": "need_user_input",
  "question": "你要把待办记到哪一天？",
  "missingInformation": ["todo_date"]
}
```

UI 行为：

- 消息流展示 Agent 的问题。
- 输入框 placeholder 显示“回复补充信息...”。
- 提交时仍使用同一个 `sessionId`。
- 请求体中标记当前输入是对 pending question 的回复。
- 不创建新 session。

## 7. Runtime 详情面板

右侧面板建议使用 tab 分组：

```text
State | Steps | Tools | Trace | Config
```

### 7.1 State tab

展示当前 session/run 的关键 state：

- goal objective。
- success criteria。
- constraints。
- side effects allowed。
- known facts。
- pending items。
- budgets 剩余量。
- waitingForUser。
- done。

### 7.2 Steps tab

按时间线展示每轮 loop：

```text
Step 1: judgement -> tool_call(search)
Step 2: observation -> search success
Step 3: judgement -> tool_call(todo)
Step 4: observation -> todo success
Step 5: judgement -> final
```

每个 step 可展开查看：

- judgement type。
- reason 摘要。
- expected observation。
- validation result。
- duration。

### 7.3 Tools tab

展示当前 session 可用工具和本轮调用历史：

- 已启用工具列表。
- schema 摘要。
- sideEffect。
- riskLevel。
- 调用次数。
- 最近错误。

禁用工具不需要展示给普通用户，但调试模式可以显示。

### 7.4 Trace tab

展示脱敏后的 trace event：

- `input_received`
- `judgement_created`
- `tool_call_requested`
- `tool_call_completed`
- `result_built`

Trace tab 默认只展示摘要。完整原始 trace 需要调试开关或开发者权限。

### 7.5 Config tab

只读展示与当前运行相关的配置快照：

- `agent.max_steps`
- `agent.max_tool_calls`
- `context.max_messages`
- `tools.exposed`
- `tools.enabled`
- `parser.require_structured_output`
- `trace.enabled`

不展示密钥、真实服务地址和内部环境变量。

## 8. 前后端接口契约

### 8.1 发送消息

```http
POST /api/agent/runs
```

请求：

```json
{
  "userId": "user_001",
  "sessionId": "session_weather_todo",
  "message": "帮我查一下今天上海天气，然后记到待办里",
  "client": "web"
}
```

响应：

```json
{
  "runId": "run_001",
  "sessionId": "session_weather_todo",
  "status": "completed",
  "answer": "已查到上海今天的天气，并创建待办：查看上海天气。",
  "stopReason": "final_answer",
  "usage": {
    "steps": 5,
    "toolCalls": 2,
    "elapsedMs": 1840
  },
  "events": []
}
```

MVP 可以先使用普通 HTTP 请求返回最终结果。后续建议升级为 Server-Sent Events 或 WebSocket，以便流式展示 step 和工具调用。

### 8.2 运行事件流

推荐事件流接口：

```http
GET /api/agent/runs/:runId/events
```

事件类型：

```ts
type AgentRunEvent =
  | { type: "run_started"; runId: string; sessionId: string }
  | { type: "input_received"; summary: string }
  | { type: "judgement"; step: number; actionType: string; summary: string }
  | { type: "tool_call_started"; step: number; toolName: string; inputSummary: string }
  | { type: "tool_call_finished"; step: number; toolName: string; status: string; outputSummary?: string; errorCode?: string }
  | { type: "result"; status: string; stopReason: string; answer?: string; question?: string; message?: string }
  | { type: "usage"; steps: number; toolCalls: number; elapsedMs: number };
```

UI 根据事件增量更新消息流和 runtime 面板。

### 8.3 Session 列表

```http
GET /api/sessions?userId=user_001
POST /api/sessions
GET /api/sessions/:sessionId
DELETE /api/sessions/:sessionId
```

Session 列表响应：

```json
{
  "items": [
    {
      "sessionId": "session_weather_todo",
      "title": "上海天气和待办",
      "status": "completed",
      "updatedAt": "2026-07-05T21:30:00+08:00",
      "summary": "查询上海天气并创建待办"
    }
  ]
}
```

### 8.4 Trace 查询

```http
GET /api/agent/runs/:runId/trace
```

响应只返回脱敏摘要：

```json
{
  "runId": "run_001",
  "events": [
    {
      "type": "tool_call_completed",
      "step": 2,
      "toolName": "search",
      "status": "success",
      "durationMs": 820,
      "outputSummary": "返回 3 条天气相关结果"
    }
  ]
}
```

## 9. 前端状态管理

前端建议拆成三类状态：

| 状态 | 来源 | 说明 |
| --- | --- | --- |
| Server state | API | sessions、messages、runs、trace、tools |
| Runtime stream state | SSE/WebSocket | 当前 run 的增量事件 |
| Local UI state | 浏览器 | 当前选中的 tab、面板展开、草稿输入 |

推荐核心 store：

```ts
type WebUIState = {
  currentUserId: string;
  currentSessionId?: string;
  sessions: SessionSummary[];
  messagesBySession: Record<string, WebMessage[]>;
  activeRun?: RunViewState;
  runtimePanel: {
    visible: boolean;
    tab: "state" | "steps" | "tools" | "trace" | "config";
  };
  composer: {
    text: string;
    submitting: boolean;
    mode: "new_input" | "clarification_reply";
  };
};
```

注意：

- session 切换时不能复用另一个 session 的 messages 或 pendingQuestion。
- active run 结束后，要把 result 写入当前 session 的消息流。
- 如果事件流断开，UI 应通过 run 查询接口补齐最终状态。

## 10. 组件拆分

建议组件结构：

```text
WebUIRoot
  AppShell
    SessionSidebar
      SessionList
      NewSessionButton
    AgentWorkspace
      MessageTimeline
        UserBubble
        AgentAnswer
        AgentQuestion
        ToolStatusCard
        SystemStatusNotice
      Composer
      ConfirmationBar
    RuntimePanel
      StateTab
      StepsTab
      ToolsTab
      TraceTab
      ConfigTab
```

组件职责：

| 组件 | 职责 |
| --- | --- |
| `SessionSidebar` | 管理 session 切换和新建 |
| `MessageTimeline` | 渲染用户可读对话和工具摘要 |
| `Composer` | 提交新输入或追问回复 |
| `ToolStatusCard` | 展示工具调用进度、结果和错误 |
| `ConfirmationBar` | 对副作用或高风险动作进行确认 |
| `RuntimePanel` | 展示结构化运行详情 |

## 11. 权限与安全展示

WebUI 需要与 Runtime 的 policy guard 对齐。

### 11.1 副作用动作

当工具 `sideEffect` 为 `write` 或 `external` 时：

- UI 展示明显的动作摘要。
- 如果后端要求确认，输入区上方显示确认条。
- 用户确认后发送确认 token 或 confirmation id。
- 用户拒绝后返回取消事件，不让工具继续执行。

### 11.2 敏感信息

UI 不展示：

- system prompt。
- chain-of-thought。
- API key。
- 真实内部服务地址。
- 未脱敏工具完整输出。
- 其他 session 的上下文。

如果用户要求查看“思考过程”，UI 只展示结构化 step 摘要和工具调用理由摘要。

## 12. 错误与空状态

### 12.1 空 session

展示一个可直接输入的工作台，不做营销式落地页。

输入框占据主要操作焦点，提供简短 placeholder：

```text
输入任务或问题...
```

### 12.2 工具失败

工具失败时，主消息流展示短提示：

```text
todo 工具执行失败，待办尚未写入。
```

详情面板展示：

- error code。
- recoverable。
- duration。
- attempts。
- traceId。

### 12.3 预算停止

当 `stopReason = max_steps_exceeded` 或 `max_tool_calls_exceeded`：

- 主消息流说明任务未可靠完成。
- 展示已完成部分和未完成部分。
- 提供“继续本 session”入口，用户可以补充指令后继续。

### 12.4 事件流中断

事件流中断时：

- UI 显示连接状态。
- 自动调用 run status API 查询最终状态。
- 不重复提交用户消息。

## 13. MVP 范围

第一版 WebUI 建议只做这些能力：

- session 新建、切换、列表展示。
- 文本输入和消息流。
- 普通 HTTP 提交消息并展示最终 result。
- 展示 `completed`、`need_user_input`、`stopped`、`failed` 四类结果。
- 工具调用摘要卡片。
- runtime 详情面板中的 State、Steps、Trace 三个 tab。
- 同一用户多 session 隔离。
- 追问回复沿用原 session。
- 基础错误提示和 traceId 展示。

暂不做：

- 多 Agent 协作图。
- 拖拽式工作流。
- 完整权限后台。
- 多模态附件。
- 在线 prompt 编辑。
- 工具 schema 可视化编辑器。

## 14. 后续增强

MVP 稳定后再逐步增加：

- SSE/WebSocket 实时运行事件。
- 工具执行中的取消按钮。
- run resume 和历史 run 对比。
- session 搜索和标签。
- trace 高级过滤。
- 工具调用参数 diff。
- context 压缩前后对比。
- 调试模式权限体系。

## 15. 测试方案

WebUI 至少覆盖这些测试：

| 测试场景 | 期望 |
| --- | --- |
| 新建 session | 生成独立 sessionId，消息流为空 |
| 同一用户两个 session | 切换后消息和 pendingQuestion 不串 |
| 普通 final result | 展示 agent answer |
| need_user_input | 展示追问，下一次提交仍使用原 session |
| tool observation | 展示工具状态卡片 |
| tool failed | 主消息提示失败，详情面板有 error code |
| stopped by budget | 展示 stop reason 和未完成状态 |
| trace 展开 | 只展示脱敏摘要 |
| 事件流中断 | 通过 run status 补齐状态 |

## 16. 设计原则

- UI 使用结构化 runtime 字段驱动，不从自然语言里猜状态。
- 对话正文面向用户，runtime 面板面向调试。
- 工具调用可见但不过度暴露内部实现。
- 多 session 隔离是基础能力，不是后续优化。
- `need_user_input` 是续接原任务，不是新任务。
- `completed` 只能展示 Runtime 校验后的 final answer。
- `stopped` 和 `failed` 不能伪装成完成。
- `blocked` 不是独立状态，应展示为 `stopped + stopReason=blocked`。
- trace 默认摘要化和脱敏。

## 17. 总结

当前 Agent 框架已经把 runtime 拆成输入、state、context、judgement、tool call、observation、result 和 trace。WebUI 应直接围绕这些结构设计：

```text
Session -> Message -> Run -> Step -> Tool Observation -> Result -> Trace
```

第一版重点是把单 Agent loop 的真实运行过程清楚呈现出来：用户能顺畅完成任务，开发者能定位每一步为什么发生。这样 WebUI 既能作为产品入口，也能作为 Agent Runtime 的调试面板。
