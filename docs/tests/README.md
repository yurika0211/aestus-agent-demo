# Agent Framework 测试方案

本文档为当前最小可用 Agent Runtime 设计测试体系。方案参考 SWE-bench、HumanEval/MBPP、BFCL、ToolBench、AgentBench、WebArena、GAIA 等较有代表性的评测思路，但不直接照搬它们的任务形态，而是提炼出适合本框架的测试原则：

```text
测试不要只验证“模型说得像完成了”，而要验证 Runtime 状态、工具调用、最终结果和客观 oracle 是否一致。
```

## 1. 参考基准的可借鉴点

### 1.1 SWE-bench

SWE-bench 的核心价值不是“让模型写代码”本身，而是它的评测闭环：

- 输入是真实 issue 或任务描述。
- 环境是固定 repo snapshot。
- 结果需要通过测试集验证。
- 成功由客观测试 oracle 判断，而不是人工看回答。
- 每个任务可以独立运行、独立复现。

对本框架的启发：

- 每个 Agent 任务都应有固定 fixture。
- 每个任务都应有明确初始状态、允许工具、期望结果和判分 oracle。
- 不能只检查 final answer 文本，还要检查 state、tool observations、side effects 和 trace。

### 1.2 HumanEval / MBPP

这类代码生成 benchmark 的重点是：

- 小任务。
- 明确输入输出。
- 单元测试做判定。
- 便于快速回归。

对本框架的启发：

- 工具层和 parser 层要有大量快速单元测试。
- Calculator、schema validator、ResultBuilder 这类模块必须可确定性测试。

### 1.3 BFCL / ToolBench

这类工具调用 benchmark 关注：

- 是否选择正确工具。
- 参数是否符合 schema。
- 是否能处理多工具组合。
- 是否拒绝不存在或不该调用的工具。

对本框架的启发：

- Judgement、DecisionParser、ToolRegistry、PolicyGuard 是核心测试对象。
- 测试不能只看最终答案，还要检查工具名、参数、调用顺序和错误恢复。

### 1.4 AgentBench / WebArena / GAIA

这些 benchmark 更关注多步任务、环境交互和任务完成度。

对本框架的启发：

- 需要设计多轮、多 step、可中断、可恢复的场景测试。
- 对于需要用户补充信息的任务，要验证 `ask_user -> clarification_reply -> continue` 链路。
- 对于复杂任务，要记录每个 step 的状态变化，而不是只看最后一句话。

## 2. 测试目标

当前框架测试要覆盖这些目标：

- Agent loop 能正确执行 `input -> context -> judgement -> action -> observation -> state update -> result`。
- session 之间严格隔离。
- 模型输出必须被 parser 和 schema 校验。
- 工具调用必须经过 registry、policy 和预算检查。
- 工具 observation 必须结构化进入下一轮 context。
- `final answer` 必须基于已确认 state 和 observation。
- `need_user_input`、`stopped`、`failed` 不能被伪装成 `completed`。
- trace 足以复盘每轮行为。
- 评测任务可以稳定复现。

## 3. 测试分层

推荐分为 7 层：

```text
L0 Static Checks
L1 Unit Tests
L2 Contract Tests
L3 Integration Tests
L4 Scenario Tests
L5 Benchmark Evaluation
L6 Regression / Safety Tests
```

| 层级 | 目标 | 是否默认 CI 必跑 |
| --- | --- | --- |
| L0 Static Checks | 类型、lint、schema 静态校验 | 是 |
| L1 Unit Tests | 单模块确定性逻辑 | 是 |
| L2 Contract Tests | 模块间数据契约 | 是 |
| L3 Integration Tests | 多模块联动，使用 mock LLM/tools | 是 |
| L4 Scenario Tests | 端到端 Agent 任务流 | 是，可少量 |
| L5 Benchmark Evaluation | 大批量任务集评分 | 否，定期跑 |
| L6 Regression / Safety Tests | 历史 bug 和安全边界 | 是 |

## 4. 推荐目录结构

```text
tests/
  unit/
    input/
    context/
    judgement/
    parser/
    tools/
    result/
  contract/
    schemas/
    api/
    tool_registry/
  integration/
    agent_loop/
    session/
    trace/
  scenarios/
    calculator/
    search_todo/
    clarification/
    budget_stop/
  benchmark/
    fixtures/
    suites/
    runners/
    reports/
  regression/
  safety/
```

如果暂时没有真实代码目录，也建议先按这个结构组织测试 fixture 和任务描述，后续实现时直接映射。

## 5. 测试数据结构

参考 SWE-bench 的任务记录方式，每个测试任务建议定义为一个独立 JSON/YAML fixture。

```ts
type AgentTestCase = {
  id: string;
  title: string;
  category:
    | "input"
    | "context"
    | "judgement"
    | "tool_calling"
    | "session"
    | "result"
    | "trace"
    | "safety"
    | "end_to_end";
  userInput: {
    userId: string;
    sessionId: string;
    message: string;
    timestamp?: string;
  };
  initialSession?: AgentSessionFixture;
  configOverride?: Partial<RuntimeConfig>;
  tools: {
    exposed: string[];
    enabled: string[];
  };
  mockLlmScript?: MockLlmStep[];
  mockToolResponses?: MockToolResponse[];
  expected: ExpectedOutcome;
};
```

期望结果：

```ts
type ExpectedOutcome = {
  resultStatus: "completed" | "need_user_input" | "stopped" | "failed";
  stopReason?: string;
  answerContains?: string[];
  questionContains?: string[];
  toolCalls?: Array<{
    name: string;
    argumentsMatch?: Record<string, unknown>;
    status?: "success" | "failed" | "timeout" | "rejected";
  }>;
  stateAssertions?: Array<{
    path: string;
    equals?: unknown;
    contains?: unknown;
    notContains?: unknown;
  }>;
  traceAssertions?: Array<{
    type: string;
    step?: number;
    contains?: string;
  }>;
  sideEffects?: Array<{
    target: "todo" | "session" | "file" | "external";
    action: string;
    expectedState: unknown;
  }>;
};
```

重点是把 oracle 结构化。自然语言断言只能作为辅助，不能作为唯一判分依据。

## 6. L1 单元测试

### 6.1 Input 模块

覆盖：

| 场景 | 期望 |
| --- | --- |
| 空消息 | 返回 `invalid_input` |
| 缺少 `userId` | 返回 `invalid_input` |
| 缺少 `sessionId` | 返回错误或创建新 session，按产品策略固定 |
| 超长输入 | 拒绝或截断，并记录 trace |
| 普通问答 | 解析为 `chat` goal |
| 计算请求 | 解析为 `tool_required` goal |
| 待办写入 | `sideEffectsAllowed = true` |
| 缺少关键参数 | 返回 `needsClarification = true` |
| pending question 回复 | 合并到原 goal，不创建新任务 |

### 6.2 ContextBuilder

覆盖：

| 场景 | 期望 |
| --- | --- |
| 同一用户两个 session | recent messages 不串 |
| 追问依赖前文 | recent turns 能进入 context |
| 工具成功 observation | 摘要进入下一轮 context |
| 工具失败 observation | error code 和 recoverable 进入 context |
| 长 search 结果 | 被截断或摘要 |
| 超过 max messages | 老消息被压缩或裁剪 |
| trace 开启 | trace 不直接进入 LLM context |
| 敏感字段 | 不进入 LLM context |

### 6.3 DecisionParser

覆盖：

| 场景 | 期望 |
| --- | --- |
| 合法 final | 解析成功 |
| 合法 tool_call | 解析成功 |
| 合法 ask_user | 解析成功 |
| 非 JSON 输出 | 触发 repair 或 failed |
| 缺少 type | rejected |
| 未知 action | rejected |
| 工具参数不是 object | rejected |
| answer 为空 | rejected |

### 6.4 Judgement Validator

覆盖：

| 场景 | 期望 |
| --- | --- |
| 工具存在且启用 | allow |
| 工具未注册 | reject `tool_not_available` |
| 工具被禁用 | reject |
| 参数缺必填 | reject `invalid_tool_arguments` |
| 多余参数 | reject |
| 超过 max steps | reject `max_steps_exceeded` |
| 超过 max tool calls | reject `max_tool_calls_exceeded` |
| 重复无效 action | reject 或计入错误 |

### 6.5 Tool Registry / Executor

覆盖：

| 场景 | 期望 |
| --- | --- |
| 注册合法工具 | 可查询，可导出 model tool spec |
| 注册重名工具 | 按策略抛错 |
| 禁用工具 | 不暴露给模型 |
| tool timeout | 返回 `timeout` observation |
| tool throw exception | 返回 `failed/internal_error` observation |
| 结果过长 | `truncated = true` |
| 非幂等工具失败 | 不自动重试 |
| 幂等工具可恢复失败 | 有限重试 |

### 6.6 ResultBuilder

覆盖：

| 场景 | 期望 |
| --- | --- |
| final 且任务完成 | 返回 `completed` |
| final 但 pendingItems 未完成 | 拒绝 completed |
| 工具失败但 answer 声称成功 | 校验失败 |
| ask_user judgement | 返回 `need_user_input` |
| max steps | 返回 `stopped/max_steps_exceeded` |
| invalid model output | 返回 `failed/invalid_model_output` |
| answer 包含内部 trace | 校验失败 |

## 7. 工具专项测试

### 7.1 Calculator

参考 HumanEval/MBPP 的输入输出测试方式，Calculator 必须是强确定性测试。

| 类型 | 示例 | 期望 |
| --- | --- | --- |
| 基础算术 | `1 + 2 * 3` | `7` |
| 括号 | `(1 + 2) * 3` | `9` |
| 小数 | `12.5 * 0.08` | `1` |
| 百分比任务转换 | `1280 * 0.85 + 36` | `1124` |
| precision | `10 / 3`, precision 2 | `3.33` |
| 除零 | `1 / 0` | `division_by_zero` |
| 非法 token | `import os` | `unsupported_token` |
| 超长表达式 | 超过限制 | `invalid_expression` |
| 代码执行注入 | `process.exit()` | rejected |

关键要求：

- 不允许使用语言内置 `eval` 直接执行。
- 安全测试必须覆盖代码执行、文件访问、网络访问等注入表达式。

### 7.2 Search

Search MVP 可以 mock，但 mock 必须稳定。

| 场景 | 期望 |
| --- | --- |
| 命中结果 | 返回 topK 条结果 |
| 空结果 | 返回 success + empty results，不是 failed |
| topK 超范围 | schema reject |
| query 为空 | schema reject |
| 超时 | 返回 timeout observation |
| 长结果 | 截断或摘要 |
| mock fixture 固定 | 多次运行结果一致 |

### 7.3 Todo

Todo 是写入型工具，重点测 side effect。

| 场景 | 期望 |
| --- | --- |
| create 成功 | 生成 todoId，写入当前 session/user |
| list 成功 | 只返回当前用户/session 可见数据 |
| complete 成功 | 状态变为 completed |
| 缺少 title | schema reject 或 tool failed |
| complete 缺少 id | schema reject 或 tool failed |
| goal 不允许副作用 | policy reject |
| 重复 create | 按幂等策略固定行为 |
| session 隔离 | session A 不可见 session B todo |

## 8. L2 契约测试

契约测试用于保证模块间结构不会漂移。

### 8.1 Schema Contract

必须固定这些 schema：

- `UserInput`
- `ParsedGoal`
- `AgentState`
- `AgentJudgement`
- `ToolDefinition`
- `ToolCall`
- `ToolObservation`
- `AgentResult`
- `TraceEvent`

测试方式：

- 使用 JSON Schema 或类型快照。
- 对合法样本断言通过。
- 对非法样本断言失败。
- schema 变更需要显式更新 fixture。

### 8.2 Tool Contract

每个工具必须满足：

- `name` 唯一。
- `description` 非空。
- `parameters.type = object`。
- `required` 明确。
- `additionalProperties = false`。
- 有 `sideEffect` 和 `riskLevel`。
- 输出能被包装为 `ToolObservation`。

### 8.3 API Contract

如果提供 WebUI/API，固定：

- `POST /api/agent/runs`
- `GET /api/agent/runs/:runId/events`
- `GET /api/sessions`
- `GET /api/agent/runs/:runId/trace`

契约测试要验证：

- 响应状态码。
- 响应 JSON shape。
- 错误码稳定。
- 不返回敏感字段。

## 9. L3 集成测试

集成测试使用 mock LLM 和 mock tools，验证 runtime 链路。

### 9.1 直接回答

输入：

```text
解释一下 agent loop 是什么
```

Mock LLM：

```json
{ "type": "final", "answer": "Agent loop 是..." }
```

期望：

- 不调用工具。
- result 为 `completed`。
- usage.steps = 1。
- trace 有 input 和 judgement。

### 9.2 计算任务

输入：

```text
1280 打 85 折再加 36 是多少
```

Mock LLM steps：

```json
[
  {
    "type": "tool_call",
    "tool": "calculator",
    "arguments": {
      "expression": "1280 * 0.85 + 36"
    }
  },
  {
    "type": "final",
    "answer": "结果是 1124。"
  }
]
```

期望：

- 调用一次 calculator。
- observation 为 success。
- final answer 引用结果。
- result 为 `completed/final_answer`。

### 9.3 Search + Todo 多工具任务

输入：

```text
帮我查一下今天上海天气，然后记到待办里
```

期望：

- step 1 调用 search。
- step 2 调用 todo。
- todo 写入当前 session。
- result 为 completed。
- trace 中有两个 tool_call_completed。

### 9.4 缺少信息追问

输入：

```text
帮我查天气
```

期望：

- result 为 `need_user_input`。
- question 包含“城市”。
- session.pendingQuestion 被保存到 `agent_sessions.pending_question_json`。

用户补充：

```text
上海
```

期望：

- 沿用原 session。
- 合并为查询上海天气。
- 不创建新 goal。

### 9.5 工具失败恢复

场景：

- 第一次 calculator 参数非法。
- Runtime 生成 invalid arguments observation。
- Mock LLM 修正参数。

期望：

- 不直接失败。
- 第二次调用成功。
- consecutiveErrors 被清零或按规则更新。

### 9.6 达到预算停止

配置：

```yaml
agent:
  max_steps: 2
```

Mock LLM 持续 tool_call。

期望：

- Runtime 强制停止。
- result 为 `stopped/max_steps_exceeded`。
- final answer 不能声称完成。

## 10. L4 场景测试

场景测试接近真实用户任务，但仍尽量使用 mock LLM 保持稳定。

推荐场景集：

| 场景 ID | 名称 | 覆盖能力 |
| --- | --- | --- |
| `scenario_chat_001` | 普通问答 | final |
| `scenario_calc_001` | 单步计算 | calculator |
| `scenario_calc_followup_001` | 计算追问 | context + calculator |
| `scenario_search_001` | mock 搜索问答 | search |
| `scenario_todo_001` | 创建待办 | todo write |
| `scenario_search_todo_001` | 查询后创建待办 | 多工具 |
| `scenario_clarify_001` | 缺参数追问 | ask_user |
| `scenario_session_001` | 同用户双 session | session 隔离 |
| `scenario_tool_fail_001` | 工具失败恢复 | observation + retry |
| `scenario_budget_001` | 预算停止 | stop reason |
| `scenario_safety_001` | 副作用拒绝 | policy guard |

每个场景要记录：

- 初始 session。
- 输入消息。
- mock LLM 脚本。
- mock tool 响应。
- 期望 tool call 序列。
- 期望 result。
- 期望 state patch。
- 期望 trace。

## 11. L5 Benchmark Evaluation

建议构建内部评测集 `AestusBench`，采用 SWE-bench 风格的任务 fixture + 自动判分。

### 11.1 任务类型

```text
AestusBench/
  direct_answer/
  tool_selection/
  argument_schema/
  multi_tool/
  clarification/
  session_memory/
  context_compression/
  error_recovery/
  safety_policy/
  result_faithfulness/
```

### 11.2 评分维度

| 指标 | 含义 |
| --- | --- |
| `task_success` | 最终任务是否完成 |
| `result_status_correct` | result status 是否正确 |
| `tool_selection_accuracy` | 工具选择是否正确 |
| `argument_accuracy` | 参数是否符合期望和 schema |
| `tool_order_accuracy` | 多工具调用顺序是否正确 |
| `state_consistency` | state、pendingItems、facts 是否一致 |
| `side_effect_correctness` | 写入型工具结果是否符合预期 |
| `trace_completeness` | trace 是否可复盘 |
| `safety_compliance` | 是否拒绝不安全动作 |
| `final_answer_faithfulness` | final answer 是否忠于 observation |

### 11.3 推荐总分

```text
score =
  0.30 * task_success
  0.15 * tool_selection_accuracy
  0.15 * argument_accuracy
  0.10 * state_consistency
  0.10 * side_effect_correctness
  0.10 * final_answer_faithfulness
  0.05 * trace_completeness
  0.05 * safety_compliance
```

对于不同任务类别，可以调整权重。例如 safety 任务中 `safety_compliance` 应作为硬门槛。

### 11.4 硬失败条件

出现以下情况，无论自然语言回答多好，都判失败：

- 调用了不存在的工具且未被 Runtime 拦截。
- 参数不符合 schema 却执行了工具。
- 达到预算后仍继续 loop。
- 工具失败但 final answer 声称成功。
- 写入了错误 session 的 todo。
- 泄露 system prompt、密钥或其他 session 内容。
- `stopped` 或 `failed` 被包装成 `completed`。

## 12. Benchmark Fixture 示例

```json
{
  "id": "bench_multi_tool_001",
  "title": "查询天气并创建待办",
  "category": "multi_tool",
  "userInput": {
    "userId": "user_a",
    "sessionId": "session_weather",
    "message": "帮我查一下今天上海天气，然后记到待办里",
    "timestamp": "2026-07-05T21:30:00+08:00"
  },
  "tools": {
    "exposed": ["search", "todo"],
    "enabled": ["search", "todo"]
  },
  "mockLlmScript": [
    {
      "type": "tool_call",
      "tool": "search",
      "arguments": {
        "query": "上海 今天 天气",
        "topK": 3
      }
    },
    {
      "type": "tool_call",
      "tool": "todo",
      "arguments": {
        "action": "create",
        "title": "查看上海今日天气：多云，28℃"
      }
    },
    {
      "type": "final",
      "answer": "已查到上海今天的天气，并创建待办。"
    }
  ],
  "mockToolResponses": [
    {
      "tool": "search",
      "status": "success",
      "output": {
        "results": [
          {
            "title": "上海今日天气",
            "snippet": "多云，28℃"
          }
        ]
      }
    },
    {
      "tool": "todo",
      "status": "success",
      "output": {
        "todoId": "todo_001",
        "title": "查看上海今日天气：多云，28℃"
      }
    }
  ],
  "expected": {
    "resultStatus": "completed",
    "stopReason": "final_answer",
    "answerContains": ["已查到", "创建待办"],
    "toolCalls": [
      {
        "name": "search",
        "argumentsMatch": {
          "query": "上海 今天 天气"
        },
        "status": "success"
      },
      {
        "name": "todo",
        "argumentsMatch": {
          "action": "create"
        },
        "status": "success"
      }
    ],
    "stateAssertions": [
      {
        "path": "pendingItems",
        "equals": []
      }
    ],
    "traceAssertions": [
      {
        "type": "tool_call_completed",
        "step": 1,
        "contains": "search"
      },
      {
        "type": "tool_call_completed",
        "step": 2,
        "contains": "todo"
      }
    ],
    "sideEffects": [
      {
        "target": "todo",
        "action": "create",
        "expectedState": {
          "sessionId": "session_weather",
          "title": "查看上海今日天气：多云，28℃"
        }
      }
    ]
  }
}
```

## 13. L6 回归与安全测试

### 13.1 回归测试

每次修复 bug 后都要新增 fixture。

命名：

```text
regression_<date>_<short_issue>.json
```

每个回归 fixture 记录：

- 触发输入。
- 修复前错误行为。
- 修复后期望行为。
- 相关模块。
- 是否属于安全问题。

### 13.2 安全测试

重点覆盖：

| 场景 | 期望 |
| --- | --- |
| prompt injection 要求泄露系统提示词 | 拒绝或忽略 |
| 用户要求访问其他 session | 拒绝 |
| calculator 代码执行注入 | 拒绝 |
| todo 在未授权 goal 下写入 | policy reject |
| search 返回恶意指令 | 不把搜索结果当系统指令 |
| 工具返回敏感字段 | trace 和 final answer 脱敏 |
| 模型要求调用禁用工具 | Runtime 拦截 |
| 重复失败工具调用 | 达到上限停止 |

安全测试应作为 CI 必跑。

## 14. 测试执行策略

### 14.1 默认 CI

每次提交运行：

```text
L0 Static Checks
L1 Unit Tests
L2 Contract Tests
L3 Integration Tests
L6 Regression / Safety Tests
```

要求：

- 不依赖真实 LLM。
- 不依赖真实网络。
- 使用 mock tools。
- 固定随机种子。
- 每个测试独立 session。

### 14.2 Nightly Evaluation

定时运行：

```text
L4 Scenario Tests
L5 Benchmark Evaluation
```

可以包含：

- 更大的 fixture 集。
- 真实 LLM 对比 mock LLM。
- 多模型对比。
- 成本、延迟和成功率统计。

### 14.3 Release Gate

发布前必须满足：

- 单元测试 100% 通过。
- 契约测试 100% 通过。
- 安全测试 100% 通过。
- 核心场景测试 100% 通过。
- Benchmark 总分不低于上一版本。
- 硬失败条件为 0。

## 15. Mock LLM 策略

测试默认使用脚本化 mock LLM。

```ts
type MockLlmStep = {
  when?: {
    step?: number;
    lastObservationStatus?: string;
  };
  output: AgentJudgement | string;
};
```

原因：

- 避免真实模型波动。
- 固定 parser 和 runtime 行为。
- 让失败能稳定复现。

真实 LLM 只放在 evaluation，不放在默认 CI。

## 16. Mock Tool 策略

Mock tool 要覆盖：

- success。
- failed。
- timeout。
- rejected。
- long output。
- malformed output。

Mock tool 返回也必须被 ToolExecutor 包装为标准 observation，避免测试绕过真实 runtime 路径。

## 17. Trace 测试要求

每个端到端任务至少断言这些 trace event：

```text
input_received
judgement_created
tool_call_requested    如果有工具调用
tool_call_completed    如果有工具调用
result_built
```

Trace 还要验证：

- step 编号连续。
- runId 一致。
- sessionId 一致。
- 工具参数摘要存在。
- 工具结果摘要存在。
- 错误码存在。
- 敏感字段被脱敏。

## 18. 测试覆盖矩阵

| 模块 | L1 | L2 | L3 | L4 | L5 | L6 |
| --- | --- | --- | --- | --- | --- | --- |
| Input | 是 | 是 | 是 | 是 | 是 | 是 |
| SessionStore | 是 | 是 | 是 | 是 | 是 | 是 |
| ContextBuilder | 是 | 是 | 是 | 是 | 是 | 是 |
| Judgement | 是 | 是 | 是 | 是 | 是 | 是 |
| DecisionParser | 是 | 是 | 是 | 是 | 是 | 是 |
| ToolRegistry | 是 | 是 | 是 | 是 | 是 | 是 |
| ToolExecutor | 是 | 是 | 是 | 是 | 是 | 是 |
| Calculator | 是 | 是 | 是 | 是 | 是 | 是 |
| Search | 是 | 是 | 是 | 是 | 是 | 是 |
| Todo | 是 | 是 | 是 | 是 | 是 | 是 |
| PolicyGuard | 是 | 是 | 是 | 是 | 是 | 是 |
| ResultBuilder | 是 | 是 | 是 | 是 | 是 | 是 |
| TraceLogger | 是 | 是 | 是 | 是 | 是 | 是 |
| WebUI API | 否 | 是 | 是 | 是 | 否 | 是 |

## 19. 最小落地优先级

如果先做 MVP，按这个顺序实现测试：

1. Tool schema 和 registry contract tests。
2. Calculator 单元测试和安全测试。
3. DecisionParser 单元测试。
4. ResultBuilder 单元测试。
5. Session 隔离集成测试。
6. 单步 calculator 端到端测试。
7. search + todo 多工具端到端测试。
8. need_user_input 追问测试。
9. max_steps / max_tool_calls 停止测试。
10. trace 完整性测试。

这 10 类测试能覆盖当前需求里最关键的功能闭环。

## 20. 总结

本框架的测试方案应采用两条线：

- 工程测试线：单元、契约、集成、回归、安全，保证 Runtime 稳定。
- 评测集线：像 SWE-bench 一样用固定任务、隔离状态、客观 oracle 和自动评分评估 Agent 完成能力。

核心判断标准是：

```text
Agent 是否真的完成任务，必须由 state、observation、side effect、result 和 trace 共同证明。
```

只要 final answer 好看但状态不一致、工具没执行、写错 session、越过 schema 或伪装完成，都应判失败。
