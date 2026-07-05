# Agent Loop Judgement 设计方案

本文档说明 agent loop 中 LLM 如何基于 agent 上下文判断下一步：当前信息是否已经收束、是否可以最终回答、是否需要继续调用工具、是否需要用户补充信息，以及运行时代码如何校验这些判断。

一句话概括：

```text
LLM 负责判断“当前上下文是否足以推进或结束”，Runtime 负责校验“这个判断是否允许执行”。
```

## 1. Judgement 的职责

Judgement 是 agent loop 中的决策阶段。它位于 context 构建之后、action 执行之前。

```text
用户输入 / session state
  -> context builder
  -> judgement
  -> action: final / tool_call / ask_user / stop
  -> observation
  -> state update
```

Judgement 要回答 4 个问题：

- 当前上下文是否足够回答用户？
- 当前任务是否已经完成？
- 如果不能完成，下一步应该调用什么工具？
- 如果无法继续，应该问用户、停止，还是返回失败？

Judgement 不应该直接做这些事情：

- 不直接执行工具。
- 不直接修改持久化状态。
- 不绕过工具 schema 生成自由格式调用。
- 不决定是否突破 runtime 的 step、token、权限限制。
- 不把内部长思考过程当作最终答案返回给用户。

## 2. 判断输入

LLM 做 judgement 时，不应该只看到一段聊天历史，而应该看到经过整理后的 agent context。

推荐输入结构：

```ts
type JudgementContext = {
  goal: AgentGoal;
  userMessage: string;
  sessionSummary?: string;
  recentMessages: AgentMessage[];
  knownFacts: string[];
  pendingItems: string[];
  lastObservation?: ToolObservation;
  availableTools: ToolDefinition[];
  limits: RuntimeLimitsSnapshot;
  traceSummary?: string;
};
```

字段说明：

| 字段 | 说明 |
| --- | --- |
| `goal` | 当前任务目标、约束和成功标准 |
| `userMessage` | 本轮用户输入 |
| `sessionSummary` | 压缩后的历史上下文 |
| `recentMessages` | 最近几轮完整对话 |
| `knownFacts` | 已确认事实 |
| `pendingItems` | 尚未解决的问题或待执行步骤 |
| `lastObservation` | 上一个工具调用结果 |
| `availableTools` | 当前允许调用的工具及 schema |
| `limits` | 当前 step、tool call、时间、token 等剩余额度 |
| `traceSummary` | 可选的执行摘要 |

这里的重点是：judgement 看到的是“可用于决策的上下文”，不是无限增长的完整日志。

## 3. 判断输出

LLM 输出必须结构化。推荐使用以下 action schema：

```ts
type StopReason =
  | "final_answer"
  | "waiting_user"
  | "max_steps_exceeded"
  | "max_tool_calls_exceeded"
  | "max_runtime_exceeded"
  | "context_limit_exceeded"
  | "blocked"
  | "unsafe_action"
  | "unsupported_request"
  | "tool_error"
  | "tool_repeated_failure"
  | "invalid_model_output"
  | "model_error"
  | "storage_error"
  | "internal_error";

type AgentJudgement =
  | {
      type: "final";
      answer: string;
      confidence?: "low" | "medium" | "high";
      completion_reason?: string;
    }
  | {
      type: "tool_call";
      tool_call_id?: string;
      tool: string;
      arguments: Record<string, unknown>;
      reason?: string;
      expected_observation?: string;
    }
  | {
      type: "ask_user";
      question: string;
      missing_information: string[];
      reason?: string;
    }
  | {
      type: "stop";
      reason: StopReason;
      message: string;
    };
```

字段设计要点：

- `type` 是最核心字段，用于状态转移。
- `reason` 只需要短理由，不需要完整思考过程。
- `confidence` 用于辅助 runtime 做保守判断，但不能单独作为完成依据。
- `expected_observation` 用于判断工具调用是否有明确目的。
- `missing_information` 用于追问用户，避免泛泛提问。

不建议让模型输出自由文本后再用字符串正则解析工具调用。

## 4. 上下文收束判断

上下文收束指的是：当前 state 中的信息已经足以完成用户目标，不需要继续调用工具，也不需要继续询问用户。

LLM 可以按下面标准判断是否收束：

| 判断项 | 收束条件 |
| --- | --- |
| 目标明确 | 已理解用户要完成什么 |
| 必要事实齐全 | 回答或执行需要的关键信息都已存在 |
| 工具结果有效 | 最近工具 observation 能支撑最终结论 |
| 无待处理步骤 | `pendingItems` 为空或都已完成 |
| 无必须追问项 | 不存在阻止完成的缺失信息 |
| 成功标准满足 | 已达到 goal 中的成功标准 |
| 风险可接受 | 不需要用户确认的高风险动作 |

收束后，模型应输出：

```json
{
  "type": "final",
  "answer": "计算结果是 42。",
  "confidence": "high",
  "completion_reason": "用户只要求计算，calculator 已返回确定结果。"
}
```

没有收束时，模型不应该强行 final，而应该输出 `tool_call`、`ask_user` 或 `stop`。

## 5. 是否继续 Loop 的判断

当上下文未收束时，LLM 需要判断下一步是否继续 loop。

继续 loop 的典型条件：

- 用户目标需要外部信息。
- 当前结果依赖工具验证。
- 上一次工具调用失败但错误可恢复。
- 工具返回了部分信息，还需要下一步处理。
- 用户要求的是多步骤任务，当前只完成了一部分。
- session 中存在待办事项、查询事项或未完成计划。

不继续 loop 的典型条件：

- 已有足够信息可以回答。
- 缺少必要信息，只能问用户。
- 达到 runtime 限制。
- 连续失败且没有新策略。
- 请求超出工具能力范围。
- 下一步动作存在安全风险。

判断流程：

```text
1. 当前目标是否已完成？
   是 -> final
   否 -> 继续

2. 是否缺少必须由用户提供的信息？
   是 -> ask_user
   否 -> 继续

3. 是否存在合适工具能补齐信息或执行动作？
   是 -> tool_call
   否 -> stop

4. 是否接近或达到 runtime 限制？
   是 -> final 或 stop
   否 -> tool_call
```

## 6. Action 选择规则

### 6.1 选择 final

选择 `final` 的条件：

- 用户问题可以直接回答。
- 工具返回了足够信息。
- 多步骤任务已经完成。
- 没有未解决的必要条件。
- 不需要继续调用工具验证。

示例：

```json
{
  "type": "final",
  "answer": "已添加待办：今天下午 4 点查看天气提醒。",
  "confidence": "high",
  "completion_reason": "todo 工具已返回创建成功。"
}
```

### 6.2 选择 tool_call

选择 `tool_call` 的条件：

- 需要确定性计算。
- 需要查询 mock search。
- 需要读取文档。
- 需要写入 todo。
- 上一个工具结果提示需要进一步工具操作。

示例：

```json
{
  "type": "tool_call",
  "tool": "calculator",
  "arguments": {
    "expression": "(1280 * 0.15) + 36",
    "precision": 2
  },
  "reason": "需要精确计算折扣后的金额。",
  "expected_observation": "返回表达式的数值结果。"
}
```

工具调用必须满足：

- `tool` 在可用工具白名单里。
- `arguments` 符合该工具的参数 schema。
- 调用目的明确。
- 没有超过工具调用预算。

### 6.3 选择 ask_user

选择 `ask_user` 的条件：

- 缺少必要参数，无法合理假设。
- 用户意图存在多个互斥解释。
- 动作有明显副作用，需要用户确认。
- session 里没有足够上下文支持追问。

示例：

```json
{
  "type": "ask_user",
  "question": "你要把待办记到哪个日期？",
  "reason": "创建待办需要明确日期。",
  "missing_information": ["todo_date"]
}
```

提问要具体，不要问“请提供更多信息”这种泛化问题。

### 6.4 选择 stop

选择 `stop` 的条件：

- 没有可用工具支持下一步。
- 连续失败后没有新策略。
- 运行预算耗尽。
- 请求不安全或不支持。
- 上下文严重不足且无法通过追问解决。

示例：

```json
{
  "type": "stop",
  "reason": "unsupported_request",
  "message": "当前工具集不支持真实网络查询，只能使用 mock search。"
}
```

`stop` 是异常结束或受限结束，不等同于任务完成。

## 7. Context 收束的状态字段

为了让 judgement 更稳定，State 里建议维护这些字段：

```ts
type AgentState = {
  goal: AgentGoal;
  step: number;
  toolCallCount: number;
  knownFacts: string[];
  pendingItems: PendingItem[];
  lastAction?: AgentJudgement;
  lastObservation?: ToolObservation;
  consecutiveErrors: number;
  completedCriteria: string[];
  stopSignals: string[];
};
```

其中 `pendingItems` 和 `completedCriteria` 很重要。模型不应该只凭感觉判断完成，而应该对照这些字段判断还有没有未完成项。

示例：

```json
{
  "knownFacts": [
    "用户希望查询上海今天的天气",
    "用户希望把天气结果写入待办"
  ],
  "pendingItems": [
    {
      "id": "p1",
      "description": "查询上海今天的天气",
      "status": "completed"
    },
    {
      "id": "p2",
      "description": "创建待办",
      "status": "pending"
    }
  ],
  "completedCriteria": ["weather_lookup_done"]
}
```

这时 judgement 应继续调用 `todo`，而不是直接 final。

## 8. Observation 后的再判断

工具调用后，LLM 需要基于 observation 再判断是否继续。

### 8.1 成功 observation

如果工具成功返回，并且满足目标：

```json
{
  "type": "final",
  "answer": "结果是 228。",
  "confidence": "high",
  "completion_reason": "calculator 返回了确定性计算结果。"
}
```

如果工具成功返回，但只完成了一部分：

```json
{
  "type": "tool_call",
  "tool": "todo",
  "arguments": {
    "title": "查看上海天气：多云，28℃",
    "dueDate": "2026-07-05"
  },
  "reason": "天气已查询到，还需要按用户要求创建待办。",
  "expected_observation": "todo 创建成功。"
}
```

### 8.2 失败 observation

如果工具失败但可恢复：

```json
{
  "type": "tool_call",
  "tool": "calculator",
  "arguments": {
    "expression": "12 / 3"
  },
  "reason": "上次表达式格式非法，修正后重试。",
  "expected_observation": "返回合法表达式的计算结果。"
}
```

如果工具失败且不可恢复：

```json
{
  "type": "stop",
  "reason": "repeated_failure",
  "message": "工具连续失败，当前无法可靠完成任务。"
}
```

Runtime 应根据 `consecutiveErrors` 限制重试次数，不能完全依赖模型自觉停止。

## 9. Runtime 校验

LLM 的 judgement 只是候选决策，执行前必须经过 runtime 校验。

校验项：

- `type` 是否在允许范围内。
- `tool` 是否存在且已启用。
- `arguments` 是否符合工具 schema。
- 是否超过 `max_steps`。
- 是否超过 `max_tool_calls`。
- 是否超过 `max_runtime_ms`。
- 是否重复执行相同失败 action。
- 是否触发安全策略。
- 是否缺少必要 session 信息。

伪代码：

```ts
function validateJudgement(
  judgement: AgentJudgement,
  state: AgentState,
  config: RuntimeConfig
): ValidationResult {
  if (!config.parser.allowedActions.includes(judgement.type)) {
    return reject("unsupported_action");
  }

  if (state.step >= config.agent.maxSteps) {
    return reject("max_steps_exceeded");
  }

  if (judgement.type === "tool_call") {
    if (state.toolCallCount >= config.agent.maxToolCalls) {
      return reject("max_tool_calls_exceeded");
    }

    const tool = toolRegistry.get(judgement.tool);
    if (!tool || !tool.enabled) {
      return reject("tool_not_available");
    }

    const schemaResult = validateSchema(tool.parameters, judgement.arguments);
    if (!schemaResult.ok) {
      return reject("invalid_tool_arguments");
    }
  }

  return allow();
}
```

如果校验失败，runtime 可以把错误作为 observation 放回 loop，让模型修正；如果连续失败，则停止。

## 10. Prompt 设计

Judgement prompt 应明确要求模型输出结构化 action。

示例：

```text
You are the judgement module in an agent runtime.
Decide the next action based on the current goal, context, tool observations, and available tools.

Rules:
- If the goal is complete and the context is sufficient, return final.
- If more external information or action is needed and a tool can provide it, return tool_call.
- If required information is missing and cannot be inferred safely, return ask_user.
- If the task cannot continue safely or within limits, return stop.
- Use only the available tools.
- Tool arguments must match the tool schema.
- Return only valid JSON matching the AgentJudgement schema.
```

中文版本：

```text
你是 Agent Runtime 的判断模块。
请基于当前目标、上下文、工具观察结果和可用工具，决定下一步 action。

规则：
- 如果目标已经完成且上下文足够，输出 final。
- 如果需要外部信息或执行动作，并且有工具可以完成，输出 tool_call。
- 如果缺少必要信息且不能安全推断，输出 ask_user。
- 如果无法安全继续或已经接近运行限制，输出 stop。
- 只能使用 availableTools 中的工具。
- 工具参数必须符合 schema。
- 只输出符合 AgentJudgement schema 的 JSON。
```

## 11. 最小实现

MVP 直接支持四种 action：

- `final`
- `tool_call`
- `ask_user`
- `stop`

原因是当前需求已经包含追问、异常处理和最大轮次停止；如果只支持 `final/tool_call`，`need_user_input` 和预算停止会被 parser 默认拒绝。

最小实现伪代码：

```ts
async function judgeNextAction(state: AgentState): Promise<AgentJudgement> {
  const context = buildJudgementContext(state);
  const raw = await llm.generate({
    system: judgementSystemPrompt,
    messages: buildJudgementMessages(context),
    responseFormat: agentJudgementSchema,
  });

  const judgement = parseJudgement(raw);
  const validation = validateJudgement(judgement, state, config);

  if (!validation.ok) {
    return {
      type: "stop",
      reason: "unsafe_action",
      message: validation.reason,
    };
  }

  return judgement;
}
```

如果需要让模型修复格式错误，可以增加一次 repair：

```ts
const judgement = parseOrRepair(raw, {
  maxRepairAttempts: config.parser.maxRepairAttempts,
  schema: agentJudgementSchema,
});
```

## 12. 测试场景

Judgement 模块至少需要覆盖这些测试：

| 场景 | 期望 judgement |
| --- | --- |
| 用户问普通知识且无需工具 | `final` |
| 用户要求精确计算 | `tool_call: calculator` |
| calculator 成功返回 | `final` |
| search 返回信息后还要写 todo | `tool_call: todo` |
| todo 创建成功 | `final` |
| 缺少待办日期且无法推断 | `ask_user` |
| 工具不存在 | runtime 拒绝并生成错误 observation |
| 工具参数不符合 schema | runtime 拒绝并允许修正 |
| 连续工具失败 | `stop: repeated_failure` |
| 达到 max_steps | runtime 停止 |
| 上下文包含已完成 pendingItems | `final` |
| 上下文仍有 pendingItems | 继续 `tool_call` 或 `ask_user` |

测试时建议使用 mock LLM，固定输入 context 和输出 judgement，重点验证 parser、validator 和状态转移。

## 13. 设计原则

- Judgement 输出必须结构化。
- LLM 判断是否收束，Runtime 决定是否允许执行。
- `final` 必须有足够事实支撑，不能只靠模型自信。
- `tool_call` 必须有明确目标和合法参数。
- `ask_user` 必须指出缺失信息。
- `stop` 必须有稳定原因码。
- 工具 observation 必须进入下一轮 context。
- 连续失败和预算耗尽必须由代码强制停止。

## 14. 总结

Agent loop 中的 judgement 不是简单问模型“下一步怎么办”，而是让模型在受控上下文中输出一个可校验的状态转移决策。

核心设计是：

```text
Context -> LLM Judgement -> Runtime Validation -> Action -> Observation -> State Update
```

当上下文已经收束时，输出 `final`；当还缺事实或需要执行动作时，输出 `tool_call`；当缺少用户侧必要信息时，输出 `ask_user`；当无法安全继续时，输出 `stop`。

这样可以把 LLM 的语义判断能力和 Runtime 的工程约束结合起来，让 Agent 既能自主推进，又不会失控循环。
