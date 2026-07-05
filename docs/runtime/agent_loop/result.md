# Agent Loop Result 与 Final Answer 设计方案

本文档说明 agent loop 最终结果的设计，重点约束 `final answer` 应该如何生成、校验和返回。

一句话概括：

```text
Final answer 是 Agent Runtime 对外输出的用户可读结果，它必须基于已确认 state 和 observation 生成，而不是模型脱离上下文的自由发挥。
```

## 1. Result 的职责

Result 是 agent loop 对调用方返回的最终产物。它不只是一段自然语言文本，还应该包含状态、停止原因、关键 trace 摘要等结构化信息。

Result 阶段要解决这些问题：

- 当前任务是否完成。
- 如果完成，最终回答是什么。
- 如果未完成，为什么停止。
- 是否需要用户继续补充信息。
- 本轮执行调用了哪些工具。
- 是否有错误、预算耗尽或安全拦截。
- 对外展示哪些信息，对内保留哪些 trace。

Result 阶段不应该做这些事情：

- 不重新调用工具。
- 不修改 session 事实。
- 不把未经校验的工具原始输出直接返回给用户。
- 不暴露完整内部思考过程。
- 不把失败伪装成完成。

## 2. Result 类型

推荐把结果分成几类：

```ts
type AgentResult =
  | CompletedResult
  | NeedUserInputResult
  | StoppedResult
  | FailedResult;
```

### 2.1 completed

任务完成，返回最终答案。

```json
{
  "status": "completed",
  "answer": "计算结果是 228。",
  "stopReason": "final_answer",
  "traceId": "run_001"
}
```

### 2.2 need_user_input

任务尚未完成，需要用户补充信息。

```json
{
  "status": "need_user_input",
  "question": "你要把待办记到哪个日期？",
  "missingInformation": ["todo_date"],
  "stopReason": "waiting_user",
  "traceId": "run_002"
}
```

### 2.3 stopped

运行时主动停止，但不一定是系统错误。

```json
{
  "status": "stopped",
  "message": "已达到最大循环次数，当前无法继续可靠推进。",
  "stopReason": "max_steps_exceeded",
  "traceId": "run_003"
}
```

### 2.4 failed

发生不可恢复错误。

```json
{
  "status": "failed",
  "message": "工具执行连续失败，任务未完成。",
  "error": {
    "code": "tool_repeated_failure",
    "recoverable": false
  },
  "traceId": "run_004"
}
```

## 3. Final Answer 的定义

`final answer` 是 `status = completed` 时返回给用户的自然语言答案。

它必须满足：

- 回答用户当前问题。
- 基于当前 `AgentState`、`knownFacts` 和工具 `Observation`。
- 不声称完成未完成的动作。
- 不编造工具没有返回的信息。
- 不暴露内部 chain-of-thought 或完整 prompt。
- 不包含无关 trace、debug 信息或工具原始日志。
- 对失败、限制和不确定性做明确说明。

简单说：

```text
final answer 只能总结已经确认的结果，不能替 Agent Runtime 虚构执行结果。
```

## 4. Final Answer 输出约束

### 4.1 内容约束

Final answer 应包含：

- 用户真正关心的结果。
- 必要的关键数据。
- 已完成动作的明确说明。
- 未完成事项或限制，如果存在。
- 下一步需要用户做什么，如果存在。

Final answer 不应包含：

- 完整内部思考过程。
- 原始 JSON 工具调用，除非用户明确要求。
- 大段工具输出原文。
- 与用户目标无关的执行细节。
- 未验证的推断。
- “我已经做了”但实际上工具未成功的表述。

### 4.2 语义约束

| 场景 | 约束 |
| --- | --- |
| 工具成功 | 可以引用工具结果 |
| 工具失败 | 必须说明未完成或失败原因 |
| 部分完成 | 不能返回完全完成的口吻 |
| 达到预算 | 说明停止原因，不继续编造 |
| 缺少信息 | 返回需要用户补充的信息 |
| 高风险动作未执行 | 明确说明尚未执行 |

### 4.3 格式约束

默认 final answer 应该简洁：

- 普通问答：1-3 段。
- 多结果任务：可以使用短列表。
- 工具执行任务：说明结果和状态。
- 错误场景：说明原因和可恢复方式。

不要默认输出过长报告。只有用户要求详细解释时，才展开。

## 5. Final Answer 生成依据

Final answer 应从这些数据生成：

```ts
type FinalAnswerInput = {
  goal: AgentGoal;
  userMessage: string;
  knownFacts: string[];
  completedCriteria: string[];
  pendingItems: PendingItem[];
  observations: ToolObservation[];
  judgement: AgentJudgement;
  stopReason: StopReason;
};
```

推荐优先级：

```text
1. 用户当前问题
2. 已确认的工具 observation
3. AgentState 中的 knownFacts
4. completedCriteria / pendingItems
5. stopReason
6. sessionSummary
```

如果 observation 和模型推断冲突，以 observation 为准。

## 6. Result 数据结构

推荐 TypeScript 类型：

```ts
type AgentResultStatus =
  | "completed"
  | "need_user_input"
  | "stopped"
  | "failed";

type StopReason =
  | "final_answer"
  | "waiting_user"
  | "max_steps_exceeded"
  | "max_tool_calls_exceeded"
  | "max_runtime_exceeded"
  | "context_limit_exceeded"
  | "blocked"
  | "tool_error"
  | "tool_repeated_failure"
  | "invalid_model_output"
  | "model_error"
  | "storage_error"
  | "unsafe_action"
  | "unsupported_request"
  | "internal_error";

type CompletedResult = {
  status: "completed";
  answer: string;
  stopReason: "final_answer";
  traceId: string;
  usage?: AgentUsage;
};

type NeedUserInputResult = {
  status: "need_user_input";
  question: string;
  missingInformation: string[];
  stopReason: "waiting_user";
  traceId: string;
  usage?: AgentUsage;
};

type StoppedResult = {
  status: "stopped";
  message: string;
  stopReason: StopReason;
  traceId: string;
  usage?: AgentUsage;
};

type FailedResult = {
  status: "failed";
  message: string;
  stopReason: StopReason;
  error: {
    code: string;
    recoverable: boolean;
  };
  traceId: string;
  usage?: AgentUsage;
};

type AgentUsage = {
  steps: number;
  toolCalls: number;
  inputTokens?: number;
  outputTokens?: number;
  elapsedMs: number;
};
```

## 7. Stop Reason 设计

`stopReason` 是 Result 里非常重要的字段，它让上层系统知道为什么 loop 结束。

| stopReason | 含义 | Result status |
| --- | --- | --- |
| `final_answer` | 正常完成并返回最终答案 | `completed` |
| `waiting_user` | 等待用户补充信息 | `need_user_input` |
| `max_steps_exceeded` | 达到最大循环次数 | `stopped` |
| `max_tool_calls_exceeded` | 达到最大工具调用次数 | `stopped` |
| `max_runtime_exceeded` | 达到最大运行时间 | `stopped` |
| `context_limit_exceeded` | 上下文过长且无法压缩 | `stopped` 或 `failed` |
| `blocked` | 缺少必要外部条件或权限 | `stopped` |
| `tool_error` | 工具错误导致无法继续 | `failed` |
| `tool_repeated_failure` | 工具连续失败 | `failed` |
| `invalid_model_output` | 模型输出无法解析 | `failed` |
| `model_error` | 模型调用不可恢复失败 | `failed` |
| `storage_error` | 持久化读写失败 | `failed` |
| `unsafe_action` | 动作被安全策略拦截 | `stopped` |
| `unsupported_request` | 当前能力不支持 | `stopped` |
| `internal_error` | 系统内部错误 | `failed` |

`blocked` 不作为独立 `status`，统一表达为 `status = stopped` 且 `stopReason = blocked`。不要只返回 `error` 或 `done` 这种模糊字段。

## 8. Final Answer 校验

Final answer 生成后，建议做一层轻量校验。

校验项：

- `answer` 是否为空。
- 是否声称执行了失败的工具动作。
- 是否引用了不存在的 observation。
- 是否包含内部字段，例如 `tool_call`、`chain_of_thought`、`system prompt`。
- 是否在未完成时返回 completed。
- 是否过长。

伪代码：

```ts
function validateFinalAnswer(
  answer: string,
  state: AgentState,
  observations: ToolObservation[]
): ValidationResult {
  if (!answer.trim()) {
    return reject("empty_answer");
  }

  if (containsInternalTrace(answer)) {
    return reject("internal_trace_leak");
  }

  if (claimsCompletedFailedTool(answer, observations)) {
    return reject("false_completion_claim");
  }

  if (state.pendingItems.some((item) => item.status === "pending")) {
    return reject("pending_items_not_resolved");
  }

  return allow();
}
```

MVP 阶段可以先实现基础检查：非空、长度、pendingItems、失败工具状态。

## 9. 不同场景的 Final Answer 示例

### 9.1 直接回答

用户问：“Agent loop 是什么？”

```text
Agent loop 是 Agent 运行时的控制循环：模型判断下一步，系统执行动作或调用工具，再把结果放回上下文继续判断，直到任务完成或触发停止条件。
```

### 9.2 计算完成

calculator observation：

```json
{
  "status": "success",
  "result": 228,
  "expression": "(1280 * 0.15) + 36"
}
```

final answer：

```text
计算结果是 228。
```

### 9.3 工具执行完成

todo observation：

```json
{
  "status": "success",
  "todoId": "todo_001",
  "title": "查看上海天气"
}
```

final answer：

```text
已创建待办：查看上海天气。
```

### 9.4 部分完成

search 成功，但 todo 失败：

```text
已查到上海今天的天气信息，但创建待办失败：todo 工具暂时不可用。待办尚未写入。
```

注意这里不能写成“已查天气并记到待办”。

### 9.5 需要用户输入

```text
你要把这个待办记到哪一天？
```

这个场景应返回 `status = need_user_input`，不是 `completed`。

### 9.6 达到循环限制

```text
当前已达到最大循环次数，任务还没有可靠完成。已完成的部分是：查到了天气信息；未完成的部分是：创建待办。
```

这个场景应返回 `status = stopped`。

## 10. ResultBuilder 设计

建议把 Result 生成逻辑封装成 `ResultBuilder`。

```ts
class ResultBuilder {
  completed(input: FinalAnswerInput): CompletedResult {
    const answer = buildFinalAnswer(input);
    const validation = validateFinalAnswer(answer, input.state, input.observations);

    if (!validation.ok) {
      return this.failed({
        state: input.state,
        code: validation.reason,
        recoverable: true,
      });
    }

    return {
      status: "completed",
      answer,
      stopReason: "final_answer",
      traceId: input.state.traceId,
      usage: buildUsage(input.state),
    };
  }

  needUserInput(state: AgentState, judgement: AskUserJudgement): NeedUserInputResult {
    return {
      status: "need_user_input",
      question: judgement.question,
      missingInformation: judgement.missing_information,
      stopReason: "waiting_user",
      traceId: state.traceId,
      usage: buildUsage(state),
    };
  }

  stopped(state: AgentState, reason: StopReason, message: string): StoppedResult {
    return {
      status: "stopped",
      message,
      stopReason: reason,
      traceId: state.traceId,
      usage: buildUsage(state),
    };
  }
}
```

`ResultBuilder` 的价值是统一所有退出路径，避免不同模块各自拼接返回结果。

## 11. 与 Judgement 的关系

Judgement 决定是否输出 `final`，ResultBuilder 决定如何形成对外 `completed result`。

```text
LLM judgement:
  { type: "final", answer: "..." }

Runtime:
  validate judgement
  validate state completion
  build completed result
  persist session state
  return AgentResult
```

注意：

- LLM 的 `final` 不是直接返回给用户。
- Runtime 需要先检查 pendingItems、tool observations 和 stop conditions。
- 校验通过后，才包装为 `CompletedResult`。

## 12. 与 Trace 的关系

Result 可以携带 `traceId` 和 `usage`，但不建议默认返回完整 trace。

推荐：

```json
{
  "status": "completed",
  "answer": "已创建待办：查看上海天气。",
  "stopReason": "final_answer",
  "traceId": "run_001",
  "usage": {
    "steps": 3,
    "toolCalls": 2,
    "elapsedMs": 1840
  }
}
```

完整 trace 应写入日志或 trace store，需要排查时再查看。

## 13. 测试场景

Result 模块至少覆盖这些测试：

| 场景 | 期望 |
| --- | --- |
| LLM final 且无 pending item | 返回 `completed` |
| LLM final 但仍有 pending item | 拒绝 completed，返回 `failed` 或继续 loop |
| 工具失败但 answer 声称完成 | 校验失败 |
| ask_user judgement | 返回 `need_user_input` |
| 达到 max_steps | 返回 `stopped/max_steps_exceeded` |
| 模型输出空 answer | 返回 `failed/invalid_model_output` |
| final answer 包含内部 trace | 校验失败 |
| 部分完成 | 返回 `stopped` 或说明未完成，不返回 completed |
| 工具成功结果被正确摘要 | 返回简洁 final answer |

## 14. 最小实现建议

MVP 阶段可以先实现：

- `completed`
- `need_user_input`
- `stopped`
- `failed`
- `stopReason`
- `traceId`
- `usage.steps`
- `usage.toolCalls`
- final answer 非空校验
- pendingItems 未完成校验
- 工具失败不能声称完成校验

最小结果结构：

```ts
type AgentResult = {
  status: "completed" | "need_user_input" | "stopped" | "failed";
  answer?: string;
  question?: string;
  message?: string;
  stopReason: string;
  traceId: string;
  usage: {
    steps: number;
    toolCalls: number;
    elapsedMs: number;
  };
};
```

## 15. 总结

Final answer 是 Agent 对用户的最终承诺，因此必须比普通模型回复更受约束。

核心规则：

- 只能基于已确认 state 和 observation。
- 不能声称完成失败或未执行的动作。
- 不能泄露内部思考、prompt 和完整 trace。
- 未完成时要明确返回 `need_user_input`、`stopped` 或 `failed`。
- Runtime 必须校验 LLM 的 final 决策，再生成对外 Result。

推荐的结束链路是：

```text
Judgement final
  -> Runtime completion validation
  -> Final answer validation
  -> ResultBuilder.completed
  -> Return AgentResult
```
