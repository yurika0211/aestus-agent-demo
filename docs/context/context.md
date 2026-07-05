# Agent 系统中的上下文分析

本文档分析当前最小可用 Agent 系统中会出现哪些上下文，以及它们应该如何进入 session、state、LLM prompt、tool execution 和 trace。

一句话概括：

```text
Agent 里的 context 不是一份聊天历史，而是一组不同生命周期、不同用途、不同可见范围的数据集合。
```

## 1. 当前系统背景

根据当前需求，这个 Agent 系统具备这些能力：

- 接收用户输入。
- 支持多 session，且同一用户不同窗口互相隔离。
- LLM 判断直接回复还是调用工具。
- 至少支持 `calculator`、`search`、`todo` 等工具。
- 支持工具注册，包括名称、描述、参数 schema。
- 支持多轮追问。
- 支持基础 context 压缩。
- 支持最大轮次限制。
- 支持工具调用 trace 或执行日志。

因此，系统中至少会出现这些上下文：

```text
User Input Context
Session Context
Conversation Context
Task / Goal Context
Runtime State Context
Judgement Context
Tool Context
Observation Context
Result Context
Trace Context
Config Context
Error Context
```

这些上下文不是都要塞给 LLM。LLM 只应该看到完成当前判断所需的最小上下文。

## 2. 上下文总览

| 上下文 | 主要用途 | 是否进入 LLM | 生命周期 |
| --- | --- | --- | --- |
| `UserInputContext` | 表示本轮用户输入 | 是 | 单 turn |
| `SessionContext` | 区分用户和窗口，恢复历史状态 | 部分进入 | 多 turn |
| `ConversationContext` | 最近对话历史 | 是，需裁剪 | 多 turn |
| `TaskContext` | 当前目标、约束、成功标准 | 是 | 任务级 |
| `RuntimeStateContext` | step、预算、pending items | 部分进入 | 单次 run |
| `JudgementContext` | 给 LLM 判断下一步的上下文 | 是 | 单 step |
| `ToolContext` | 可用工具及 schema | 是 | 单 step 或全局 |
| `ObservationContext` | 工具执行结果 | 是，需摘要 | 单 step / 多 turn |
| `ResultContext` | 生成 final answer 的依据 | 不一定 | 单 run |
| `TraceContext` | 调试、审计、回放 | 默认不进入 | 持久化 |
| `ConfigContext` | 运行配置和限制 | 部分进入 | 应用级 |
| `ErrorContext` | 最近错误和可恢复性 | 是，摘要进入 | 单 run |

## 3. User Input Context

用户输入上下文表示本轮进入 agent loop 的原始请求和入口元信息。

建议结构：

```ts
type UserInputContext = {
  userId: string;
  sessionId: string;
  message: string;
  timestamp: string;
  metadata?: {
    client?: string;
    locale?: string;
    timezone?: string;
  };
};
```

示例：

```json
{
  "userId": "user_a",
  "sessionId": "window_1",
  "message": "帮我查一下今天上海天气，然后记到待办里",
  "timestamp": "2026-07-05T21:40:00+08:00",
  "metadata": {
    "client": "web",
    "timezone": "Asia/Shanghai"
  }
}
```

进入 LLM 的部分：

- `message`
- 必要的时间、时区、语言偏好

不建议进入 LLM 的部分：

- 内部用户 ID
- 客户端完整 metadata
- 认证信息
- request header

## 4. Session Context

Session context 用于保证同一用户不同窗口的对话互相隔离。

需求中的例子：

```text
用户 A 窗口 1：查天气记待办
用户 A 窗口 2：写周报记待办
```

这两个窗口必须是两个独立 session：

```text
session key = userId + sessionId
```

建议结构：

```ts
type SessionContext = {
  userId: string;
  sessionId: string;
  createdAt: string;
  updatedAt: string;
  summary?: string;
  recentMessages: AgentMessage[];
  knownFacts: string[];
  pendingItems: PendingItem[];
};
```

Session context 保存：

- 最近对话。
- 压缩摘要。
- 已确认事实。
- 未完成事项。
- 任务状态。

Session context 不应该混入：

- 其他 session 的消息。
- 其他用户的数据。
- 完整 trace 日志。
- 全量工具原始输出。

## 5. Conversation Context

Conversation context 是会话中的对话历史。它支持用户追问，例如：

```text
用户：帮我算一下 1280 打 85 折再加 36
Agent：结果是 1124
用户：那如果再减 50 呢？
```

第二句话里的“那”依赖前文，所以需要 conversation context。

建议结构：

```ts
type AgentMessage = {
  role: "user" | "assistant" | "tool";
  content: string;
  timestamp: string;
  name?: string;
};
```

进入 LLM 的策略：

- 保留最近 `keep_recent_turns` 轮完整对话。
- 老历史压缩成 `sessionSummary`。
- 工具消息只保留摘要和关键结构化结果。
- 不保留无关闲聊到当前任务里，除非影响用户偏好或追问指代。

## 6. Task / Goal Context

Task context 描述当前 agent loop 要完成什么，而不是用户原话本身。

建议结构：

```ts
type TaskContext = {
  objective: string;
  rawUserMessage: string;
  constraints: string[];
  successCriteria: string[];
  assumptions: string[];
};
```

示例：

```json
{
  "objective": "查询上海今天的天气并创建待办",
  "rawUserMessage": "帮我查一下今天上海天气，然后记到待办里",
  "constraints": ["使用当前 session 的 todo 工具", "不影响其他 session"],
  "successCriteria": ["获得天气结果", "成功创建待办"],
  "assumptions": ["今天按用户时区 Asia/Shanghai 计算"]
}
```

进入 LLM 的内容：

- `objective`
- `constraints`
- `successCriteria`
- 必要 `assumptions`

Task context 的价值是让 LLM 判断“任务是否完成”时有明确标准。

## 7. Runtime State Context

Runtime state context 是 agent loop 内部运行状态。它主要给 Runtime 控制循环，也有一部分需要给 LLM 参考。

建议结构：

```ts
type RuntimeStateContext = {
  runId: string;
  step: number;
  toolCallCount: number;
  maxSteps: number;
  maxToolCalls: number;
  startedAt: string;
  elapsedMs: number;
  consecutiveErrors: number;
  pendingItems: PendingItem[];
  completedCriteria: string[];
};
```

进入 LLM 的部分：

- 当前是第几步。
- 剩余 step / tool call 预算。
- pending items。
- completed criteria。
- 最近错误摘要。

不进入 LLM 的部分：

- 内部计时细节。
- 完整 runId。
- 底层异常堆栈。
- 详细 token usage。

Runtime state 的关键作用是防止无限循环。

## 8. Judgement Context

Judgement context 是真正传给 LLM 判断下一步的上下文。

它是从前面多个 context 组装出来的，不是原始数据的简单拼接。

推荐结构：

```ts
type JudgementContext = {
  systemInstruction: string;
  task: TaskContext;
  sessionSummary?: string;
  recentMessages: AgentMessage[];
  knownFacts: string[];
  pendingItems: PendingItem[];
  lastObservation?: ObservationContext;
  availableTools: ToolContext[];
  limits: {
    remainingSteps: number;
    remainingToolCalls: number;
  };
  recentErrors: ErrorContext[];
};
```

Judgement context 应该回答 LLM 的问题：

- 当前用户要什么？
- 前面发生了什么？
- 已知事实有哪些？
- 还有什么没做？
- 上一个工具返回了什么？
- 现在能调用哪些工具？
- 还剩多少运行空间？
- 下一步应该 final、tool_call、ask_user 还是 stop？

这部分是最核心的 LLM prompt context。

## 9. Tool Context

Tool context 表示当前可用工具及其调用方式。

建议结构：

```ts
type ToolContext = {
  name: string;
  description: string;
  parameters: Record<string, unknown>;
  enabled: boolean;
};
```

示例：

```json
{
  "name": "calculator",
  "description": "Evaluate a deterministic arithmetic expression and return the numeric result.",
  "parameters": {
    "type": "object",
    "properties": {
      "expression": {
        "type": "string"
      }
    },
    "required": ["expression"],
    "additionalProperties": false
  },
  "enabled": true
}
```

进入 LLM 的内容：

- 工具名称。
- 工具描述。
- 参数 schema。

不进入 LLM 的内容：

- 工具实现代码。
- API key。
- 内部 endpoint。
- 存储路径。
- 重试细节。

Runtime 必须用工具白名单和 schema 校验 LLM 的工具调用，不能只靠 prompt。

## 10. Tool Call Context

Tool call context 表示 LLM 选择调用工具后的候选动作。

建议结构：

```ts
type ToolCallContext = {
  tool: string;
  arguments: Record<string, unknown>;
  reason: string;
  step: number;
};
```

示例：

```json
{
  "tool": "calculator",
  "arguments": {
    "expression": "(1280 * 0.85) + 36"
  },
  "reason": "需要确定性计算金额。",
  "step": 1
}
```

Tool call context 在执行前必须经过：

- 工具是否启用校验。
- 参数 schema 校验。
- 权限校验。
- 超时和预算校验。
- 重复失败校验。

## 11. Observation Context

Observation context 是工具执行后的结果。它会影响下一轮 judgement。

建议结构：

```ts
type ObservationContext = {
  tool: string;
  status: "success" | "failed" | "timeout";
  summary: string;
  data?: unknown;
  error?: {
    code: string;
    message: string;
    recoverable: boolean;
  };
  durationMs: number;
};
```

示例：

```json
{
  "tool": "calculator",
  "status": "success",
  "summary": "Expression evaluated successfully. Result: 1124",
  "data": {
    "result": 1124,
    "expression": "(1280 * 0.85) + 36"
  },
  "durationMs": 8
}
```

进入 LLM 的策略：

- 成功结果：保留摘要和关键数据。
- 失败结果：保留错误码、短错误信息和是否可恢复。
- 长文本结果：截断或摘要。
- 多个历史 observation：只保留与当前任务有关的结果。

不要把完整日志、大段搜索结果或异常堆栈直接塞进 LLM。

## 12. Result Context

Result context 用于生成最终回答。

建议结构：

```ts
type ResultContext = {
  task: TaskContext;
  knownFacts: string[];
  completedCriteria: string[];
  pendingItems: PendingItem[];
  observations: ObservationContext[];
  stopReason: string;
};
```

Final answer 应基于 Result context 生成。

Result context 要保证：

- 完成了才返回 `completed`。
- 没完成就返回 `need_user_input`、`stopped` 或 `failed`。
- 不声称工具失败的动作已经完成。
- 不把内部 trace 当成用户答案。

## 13. Trace Context

Trace context 用于调试、审计和回放。它默认不应该进入 LLM。

建议结构：

```ts
type TraceContext = {
  runId: string;
  steps: Array<{
    step: number;
    judgement?: unknown;
    toolCall?: ToolCallContext;
    observation?: ObservationContext;
    durationMs: number;
  }>;
};
```

Trace context 保存：

- 每一步 LLM 输出。
- 解析后的 judgement。
- 工具调用参数。
- 工具结果摘要。
- 错误。
- 耗时。
- token usage。

默认不进入 LLM 的原因：

- 内容太长。
- 包含调试噪声。
- 可能包含敏感信息。
- 会污染模型判断。

只有在需要恢复任务或分析失败时，才把 trace 摘要化后进入 context。

## 14. Config Context

Config context 是运行配置，包括 loop、LLM、context、session、tools、trace 等配置。

进入 LLM 的部分：

- 可用工具列表。
- 当前剩余 step。
- 当前剩余工具调用次数。
- 需要遵守的输出 schema。

不进入 LLM 的部分：

- 模型 API key。
- 存储路径。
- 日志路径。
- provider 内部配置。
- 完整配置文件。

Config context 主要由 Runtime 使用，LLM 只需要知道和决策直接相关的限制。

## 15. Error Context

Error context 表示最近发生的可恢复或不可恢复错误。

建议结构：

```ts
type ErrorContext = {
  source: "llm" | "parser" | "tool" | "runtime";
  code: string;
  message: string;
  recoverable: boolean;
  count: number;
};
```

进入 LLM 的方式：

```text
上一次 calculator 调用失败，原因是 expression 为空。这个错误可恢复，请修正参数后重试。
```

不要传：

- 完整异常堆栈。
- 内部文件路径。
- API 响应里的敏感字段。

Error context 的作用是帮助 LLM 修正下一步，而不是让它分析底层系统。

## 16. 压缩后的 Context

当 conversation context 或 observation context 过长时，需要压缩。

建议压缩产物：

```ts
type CompressedContext = {
  summary: string;
  knownFacts: string[];
  unresolvedItems: string[];
  importantObservations: string[];
  droppedReason: string;
};
```

压缩时保留：

- 用户目标。
- 最近关键指代。
- 已确认事实。
- 未完成事项。
- 最近工具结果。
- 用户偏好和明确约束。

压缩时可以丢弃：

- 重复寒暄。
- 已经失效的中间步骤。
- 长工具原文。
- 低价值日志。
- 被新事实覆盖的旧推测。

## 17. 哪些内容应该塞入 LLM Context

推荐进入 LLM 的内容：

- 当前用户输入。
- 当前任务目标。
- 当前 session 摘要。
- 最近几轮对话。
- 已确认事实。
- 未完成事项。
- 最近工具 observation 摘要。
- 可用工具名称、描述和参数 schema。
- 当前剩余 step / tool call 预算。
- 最近可恢复错误摘要。
- 输出格式要求。

最小可用版本可以组装成：

```ts
type LlmContext = {
  instruction: string;
  userMessage: string;
  task: TaskContext;
  sessionSummary?: string;
  recentMessages: AgentMessage[];
  knownFacts: string[];
  pendingItems: PendingItem[];
  lastObservation?: ObservationContext;
  availableTools: ToolContext[];
  limits: {
    remainingSteps: number;
    remainingToolCalls: number;
  };
};
```

## 18. 哪些内容不应该塞入 LLM Context

不建议进入 LLM 的内容：

- 其他用户或其他 session 的消息。
- 完整 trace。
- 完整工具原始输出。
- 完整异常堆栈。
- API key、token、cookie。
- 数据库连接信息。
- 工具实现代码。
- 大量无关历史消息。
- 已经过期的中间推测。
- 内部存储路径。
- 完整配置文件。

原因：

- 增加 token 成本。
- 降低模型判断质量。
- 增加隐私和安全风险。
- 容易让模型引用过期或无关信息。

## 19. ContextBuilder 设计

建议实现一个单独的 `ContextBuilder`，负责从 state 和 session 里构建 LLM context。

职责：

- 从 session store 读取当前 session。
- 合并本轮 user input。
- 提取 task context。
- 选择最近消息。
- 加载 session summary。
- 加入 known facts 和 pending items。
- 加入最近 observation。
- 注入可用工具 schema。
- 注入剩余 runtime limits。
- 执行截断和压缩。

伪代码：

```ts
function buildJudgementContext(
  input: UserInputContext,
  session: SessionContext,
  state: RuntimeStateContext,
  tools: ToolContext[],
  config: RuntimeConfig
): JudgementContext {
  const recentMessages = selectRecentMessages(
    session.recentMessages,
    config.context.keepRecentTurns
  );

  const lastObservation = selectLastRelevantObservation(state);

  return {
    systemInstruction: buildJudgementInstruction(),
    task: buildTaskContext(input, session),
    sessionSummary: session.summary,
    recentMessages,
    knownFacts: session.knownFacts,
    pendingItems: session.pendingItems,
    lastObservation,
    availableTools: tools.filter((tool) => tool.enabled),
    limits: {
      remainingSteps: state.maxSteps - state.step,
      remainingToolCalls: state.maxToolCalls - state.toolCallCount,
    },
    recentErrors: selectRecentRecoverableErrors(state),
  };
}
```

## 20. 当前系统的最小 Context 集合

MVP 阶段建议先实现这些：

```ts
type MinimalAgentContext = {
  user: {
    userId: string;
    sessionId: string;
    message: string;
  };
  session: {
    summary?: string;
    recentMessages: AgentMessage[];
  };
  task: {
    objective: string;
  };
  state: {
    step: number;
    maxSteps: number;
    toolCallCount: number;
    maxToolCalls: number;
  };
  tools: ToolContext[];
  lastObservation?: ObservationContext;
};
```

这个最小集合已经可以支持：

- 多 session 隔离。
- 多轮追问。
- 工具调用。
- 工具结果回填。
- 最大轮次限制。
- 简单 context 裁剪。

## 21. 测试场景

Context 模块至少需要覆盖：

| 场景 | 期望 |
| --- | --- |
| 同一用户两个 session | 上下文互相隔离 |
| 用户追问“那再加 10 呢” | 能带上上一轮计算结果 |
| 工具返回后继续判断 | observation 进入下一轮 context |
| search 返回长文本 | 进入 LLM 前被截断或摘要 |
| 超过 max_messages | 旧消息被压缩或裁剪 |
| 工具失败 | 错误摘要进入下一轮 context |
| trace 开启 | trace 写日志但不直接进入 LLM |
| todo 已创建 | pending item 更新为 completed |
| todo 未创建 | final answer 不能声称完成 |

## 22. 总结

当前 Agent 系统会出现多种上下文，核心区别是：

- `SessionContext` 负责多轮记忆和窗口隔离。
- `ConversationContext` 负责支持追问。
- `TaskContext` 负责明确目标和成功标准。
- `RuntimeStateContext` 负责控制 loop 边界。
- `JudgementContext` 负责给 LLM 判断下一步。
- `ToolContext` 负责告诉 LLM 可调用什么工具。
- `ObservationContext` 负责把工具结果反馈给下一轮。
- `ResultContext` 负责生成最终答案。
- `TraceContext` 负责调试，不默认进入 LLM。

实现时最重要的原则是：

```text
不要把所有东西都叫 context 后直接塞给 LLM。
Runtime 保存完整状态，ContextBuilder 只把当前判断需要的最小信息交给 LLM。
```
