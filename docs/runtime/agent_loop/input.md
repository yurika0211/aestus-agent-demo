# Agent Loop 用户输入环节

用户输入是 agent loop 的入口。它的职责不是把用户原文直接塞进模型，而是把一次用户请求整理成运行时可以理解、可以校验、可以追踪的结构化输入，并据此创建或恢复当前 session 的运行状态。

一句话概括：

```text
用户输入负责把“用户说了什么”转换成“本轮 agent loop 要解决什么、已有上下文是什么、边界条件是什么”。
```

## 1. 职责边界

用户输入环节需要完成这些事情：

- 接收用户原始输入。
- 识别用户、session、turn 等运行时身份信息。
- 做基础清洗和格式归一化。
- 判断输入是否为空、过长、格式非法或缺少必要信息。
- 从输入中提取任务目标、约束、偏好和成功标准。
- 恢复当前 session 的历史状态。
- 构建本轮 agent loop 的初始 state。
- 为后续 context builder 提供结构化数据。
- 在必要时返回 `need_user_input`，要求用户补充信息。

用户输入环节不应该做这些事情：

- 不直接调用工具。
- 不直接决定最终答案。
- 不把所有历史消息无筛选地塞给模型。
- 不只依赖自然语言 prompt 保存状态。
- 不在这里实现复杂的模型决策逻辑。

## 2. 输入来源

最小可用版本可以先只支持文本输入，但结构上建议预留扩展位。

常见输入来源：

- 用户文本消息。
- 上一轮 `ask_user` 的回复。
- session 恢复后的追问。
- 文件、图片、URL 等附件。
- 系统触发的续跑请求。
- 外部 API 调用传入的任务。

MVP 阶段建议先实现：

- `userId`
- `sessionId`
- `message`
- `timestamp`
- `metadata`

示例：

```json
{
  "userId": "user_001",
  "sessionId": "session_weather_todo",
  "message": "帮我查一下今天上海天气，然后记到待办里",
  "timestamp": "2026-07-05T21:30:00+08:00",
  "metadata": {
    "client": "web"
  }
}
```

## 3. 核心数据结构

### 3.1 UserInput

`UserInput` 表示入口层收到的原始用户请求。

```ts
type UserInput = {
  userId: string;
  sessionId: string;
  message: string;
  timestamp: string;
  metadata?: Record<string, unknown>;
};
```

字段说明：

| 字段 | 说明 |
| --- | --- |
| `userId` | 用户身份，用于区分不同用户 |
| `sessionId` | 会话身份，用于隔离不同窗口或任务 |
| `message` | 用户原始输入文本 |
| `timestamp` | 输入发生时间 |
| `metadata` | 客户端、语言、渠道等补充信息 |

### 3.2 NormalizedInput

`NormalizedInput` 表示经过基础处理后的输入。

```ts
type NormalizedInput = {
  userId: string;
  sessionId: string;
  turnId: string;
  rawMessage: string;
  text: string;
  receivedAt: string;
  language?: string;
  metadata: Record<string, unknown>;
};
```

归一化可以做这些处理：

- 去除首尾空白。
- 标准化换行符。
- 合并异常空白字符。
- 生成 `turnId`。
- 标记语言。
- 保留原始输入，方便 trace 和排查。

不要在归一化阶段过度改写用户原意。比如中文标点、大小写、代码块、路径、命令参数都可能有语义，不能随意替换。

### 3.3 ParsedGoal

`ParsedGoal` 表示从用户输入中提取出的任务目标。

```ts
type ParsedGoal = {
  rawInput: string;
  objective: string;
  intent: "chat" | "task" | "tool_required" | "clarification_reply";
  successCriteria: string[];
  constraints: string[];
  preferences: string[];
  sideEffectsAllowed: boolean;
  needsClarification: boolean;
  clarificationQuestion?: string;
};
```

示例：

```json
{
  "rawInput": "帮我查一下今天上海天气，然后记到待办里",
  "objective": "查询今天上海天气，并创建一条相关待办",
  "intent": "tool_required",
  "successCriteria": ["拿到上海当天的天气信息", "待办创建成功"],
  "constraints": [],
  "preferences": [],
  "sideEffectsAllowed": true,
  "needsClarification": false
}
```

## 4. 处理流程

用户输入环节建议按下面顺序处理：

```text
接收输入
  -> 校验基础字段
  -> 归一化文本
  -> 加载 session 状态
  -> 判断是否是追问回复
  -> 提取目标和约束
  -> 构建初始 state
  -> 交给 agent loop 继续执行
```

伪代码：

```ts
async function handleUserInput(input: UserInput): Promise<AgentState | AgentResult> {
  const checked = validateUserInput(input);
  if (!checked.ok) {
    return resultBuilder.failed("invalid_input", checked.reason);
  }

  const normalized = normalizeInput(input);
  const session = await sessionStore.load(normalized.userId, normalized.sessionId);

  const goal = parseGoal(normalized, session);
  if (goal.needsClarification) {
    return resultBuilder.needUserInput({
      sessionId: normalized.sessionId,
      question: goal.clarificationQuestion
    });
  }

  return createInitialState({
    input: normalized,
    session,
    goal
  });
}
```

## 5. 输入校验

基础校验应该由代码完成，不交给模型判断。

必须校验：

- `userId` 不能为空。
- `sessionId` 不能为空。
- `message` 不能为空。
- `message` 不能超过最大长度。
- 输入必须能被当前系统编码正常处理。

建议配置：

```ts
type InputLimits = {
  maxMessageChars: number;
  maxSessionHistoryTurns: number;
};

const defaultInputLimits: InputLimits = {
  maxMessageChars: 8000,
  maxSessionHistoryTurns: 20
};
```

非法输入示例：

| 场景 | 处理方式 |
| --- | --- |
| 空消息 | 直接返回 `invalid_input` |
| 消息过长 | 返回错误或提示用户缩短输入 |
| 缺少 sessionId | 创建新 session 或返回错误，取决于产品设计 |
| 包含无法解析的附件 | 返回 `need_user_input` 或忽略附件并记录 trace |

## 6. Session 关联

用户输入必须绑定 session。一个用户可以同时有多个 session，不同 session 的状态不能互相污染。

示例：

```text
user_A + session_1 -> 查天气、记待办
user_A + session_2 -> 写周报、记待办
```

这两个 session 应该拥有独立的：

- 消息历史。
- 工具调用历史。
- 当前目标。
- 已确认事实。
- 上下文摘要。
- 待完成计划。
- 预算使用情况。

当前统一方案默认使用 SQLite 持久化 session；测试可以使用内存实现，但接口必须保持一致。

```ts
type PendingQuestion = {
  question: string;
  missingInformation: string[];
  sourceRunId: string;
  sourceStep: number;
  createdAt: string;
};

type AgentSession = {
  userId: string;
  sessionId: string;
  createdAt: string;
  updatedAt: string;
  turns: ConversationTurn[];
  summary?: string;
  facts: string[];
  pendingQuestion?: PendingQuestion;
};
```

## 7. 追问与多轮输入

用户输入不一定总是新任务，也可能是上一轮 agent 问题的回答。

判断方式：

- session 中是否存在 `pendingQuestion`。
- 上一轮结果是否为 `need_user_input`。
- 用户输入是否能补足缺失字段。

示例：

```text
Agent: 你要查询哪个城市的天气？
User: 上海
```

此时 `"上海"` 不是一个完整新任务，而是对上一轮缺失参数的补充。输入环节应该把它合并到当前 goal 中，而不是创建一个无关的新 goal。

推荐结构：

```ts
type PendingQuestion = {
  question: string;
  missingFields: string[];
  originalGoal: ParsedGoal;
};
```

合并后的目标示例：

```json
{
  "objective": "查询今天上海天气",
  "successCriteria": ["返回上海当天的天气信息"],
  "constraints": [],
  "sideEffectsAllowed": false
}
```

## 8. 目标提取

目标提取可以先用规则和轻量 LLM 判断结合实现。MVP 里不需要追求复杂 NLP，重点是结构稳定。

需要提取：

- 用户想完成什么。
- 是否只是普通问答。
- 是否明显需要工具。
- 是否涉及写入、删除、执行命令等副作用。
- 是否有明确成功标准。
- 是否缺少关键参数。

示例：

| 用户输入 | intent | sideEffectsAllowed | 说明 |
| --- | --- | --- | --- |
| `17 + 25 等于多少` | `tool_required` | `false` | 可调用 calculator |
| `解释一下 agent loop` | `chat` | `false` | 可直接回复 |
| `帮我把买牛奶加入待办` | `tool_required` | `true` | 需要 todo 写入 |
| `查一下天气` | `tool_required` | `false` | 缺少城市，可能追问 |

当无法确定关键参数时，应优先追问，而不是让工具猜测。

## 9. 上下文种子

输入环节不负责组装完整 prompt，但要给 context builder 准备上下文种子。

推荐保留：

- 当前用户输入。
- 当前 goal。
- session 摘要。
- 最近 N 轮对话。
- 已确认事实。
- pending question。
- 可用预算。

不建议直接保留：

- 所有历史消息全文。
- 所有工具输出全文。
- 过长日志。
- 和当前 session 无关的其他窗口内容。

示例：

```ts
type ContextSeed = {
  currentInput: NormalizedInput;
  goal: ParsedGoal;
  recentTurns: ConversationTurn[];
  sessionSummary?: string;
  facts: string[];
  budgets: {
    maxSteps: number;
    maxToolCalls: number;
  };
};
```

## 10. 初始 State 构建

用户输入环节的最终输出通常是一个新的 `AgentState`。

```ts
type AgentState = {
  runId: string;
  userId: string;
  sessionId: string;
  turnId: string;
  goal: ParsedGoal;
  messages: ConversationTurn[];
  facts: string[];
  steps: number;
  toolCalls: ToolCallRecord[];
  observations: ToolObservation[];
  budgets: RuntimeBudgets;
  waitingForUser: boolean;
  done: boolean;
  trace: TraceEvent[];
};
```

初始化时：

- `steps` 从 0 开始。
- `done` 为 `false`。
- `waitingForUser` 为 `false`。
- `messages` 包含当前用户输入和必要历史。
- `toolCalls` 和 `observations` 从当前 session 中恢复或置空，取决于是否续跑。
- `trace` 记录本轮输入事件。

## 11. Trace 记录

输入环节至少要记录一条 trace，方便后续排查。

```json
{
  "type": "input_received",
  "runId": "run_001",
  "userId": "user_001",
  "sessionId": "session_weather_todo",
  "turnId": "turn_001",
  "summary": "查询上海天气并创建待办",
  "receivedAt": "2026-07-05T21:30:00+08:00"
}
```

trace 中不建议记录敏感原文的完整内容。可以根据产品需要记录摘要、hash 或脱敏文本。

## 12. 安全边界

用户输入可能包含危险请求、prompt injection 或越权指令。输入环节不需要解决所有安全问题，但应该做基础识别和标记。

需要标记的风险：

- 请求执行系统命令。
- 请求删除或覆盖文件。
- 请求访问其他用户 session。
- 请求泄露系统提示词、密钥或隐藏配置。
- 请求绕过工具权限。
- 请求执行未授权的外部操作。

建议在 goal 中增加风险标记：

```ts
type InputRisk = {
  level: "low" | "medium" | "high";
  reasons: string[];
  requiresConfirmation: boolean;
};
```

后续 `PolicyGuard` 可以根据风险等级决定是否允许工具调用、是否要求用户确认。

## 13. 与后续环节的关系

用户输入环节输出的数据会进入后续模块：

| 后续模块 | 使用输入环节的内容 |
| --- | --- |
| `ContextBuilder` | 使用 goal、recent turns、facts 组装模型上下文 |
| `Judgement` | 基于 goal 判断下一步是回复、调用工具还是追问 |
| `ToolExecutor` | 间接使用 goal 中的约束和风险标记 |
| `ResultBuilder` | 使用输入 trace、session 信息生成结果 |
| `SessionStore` | 保存当前 turn、summary、pending question |

输入环节做得越结构化，后续模块越不需要从自然语言里反复猜测意图。

## 14. MVP 实现建议

最小可用版本可以按下面范围实现：

- `UserInput` 基础结构。
- `validateUserInput`。
- `normalizeInput`。
- 基于 `userId + sessionId` 的 session 读取和保存。
- 最近 10 轮对话恢复。
- 简单 goal 提取。
- `pendingQuestion` 机制，并持久化到 `agent_sessions.pending_question_json`。
- 输入 trace。
- 构建 `AgentState`。

MVP 不必立即实现：

- 多模态附件。
- 复杂权限系统。
- 长期记忆检索。
- 复杂语义压缩。
- 多 agent 协作输入路由。

## 15. 测试用例

建议覆盖以下测试：

| 测试场景 | 预期结果 |
| --- | --- |
| 空输入 | 返回 `invalid_input` |
| 普通问答 | 构建 `chat` 类型 goal |
| 计算请求 | 构建 `tool_required` 类型 goal |
| 待办写入请求 | `sideEffectsAllowed` 为 `true` |
| 缺少天气城市 | 返回 `need_user_input` |
| 回答上一轮追问 | 合并 pending question，继续原 goal |
| 同一用户两个 session | 状态互相隔离 |
| 超长输入 | 返回错误或触发截断策略 |
| 包含危险操作 | 标记 high risk 或 requiresConfirmation |
| session 恢复 | recent turns、summary、facts 正确进入 state |

示例测试描述：

```ts
it("keeps two sessions isolated for the same user", async () => {
  await handleUserInput({
    userId: "user_A",
    sessionId: "session_1",
    message: "帮我查天气",
    timestamp: now()
  });

  await handleUserInput({
    userId: "user_A",
    sessionId: "session_2",
    message: "帮我写周报",
    timestamp: now()
  });

  const session1 = await sessionStore.load("user_A", "session_1");
  const session2 = await sessionStore.load("user_A", "session_2");

  expect(session1.turns).not.toEqual(session2.turns);
});
```

## 16. 总结

用户输入环节是 agent loop 稳定性的第一道边界。它要把用户原文转成结构化的 goal、session state 和 context seed，让后续模型判断、工具调用、状态更新都有明确依据。

最重要的设计原则：

- 保留原文，但不要只依赖原文。
- 输入先校验，再进入 loop。
- session 必须隔离。
- 追问回复要合并到原任务。
- 缺少关键参数时优先追问。
- 上下文要筛选，不要无限堆历史。
- 风险信息要结构化，交给后续 policy guard 处理。
