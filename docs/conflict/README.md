# Agent 设计冲突清单

本文档记录当前 `docs/` 设计文档之间存在的冲突、模糊点和建议统一方案。优先处理会直接影响实现契约的冲突，再处理默认配置和术语口径差异。

## 1. 总体结论

当前设计主线基本一致：

```text
input -> context -> judgement -> tool call -> observation -> result -> session/trace
```

主要冲突集中在这些地方：

- judgement action 集合不统一。
- `tool_call` 内部数据结构不统一。
- `pendingQuestion` 在输入、WebUI、测试中存在，但 SQLite 持久化缺字段。
- 工具白名单和前缀缓存策略存在张力。
- trace 是否默认记录模型原始输出存在冲突。
- Result status 枚举在概念文档、Result 文档和 WebUI 中不一致。
- search mock 默认值在配置文档和 search 工具文档中不一致。
- todo 与 `pendingItems` 的同步关系还不够硬。

## 2. 冲突优先级

| 优先级 | 冲突 | 影响 |
| --- | --- | --- |
| High | `ask_user/stop` action 契约不一致 | parser 可能拒绝追问和停止动作 |
| High | `tool_call` 数据结构不一致 | provider、parser、executor、测试 fixture 无法对齐 |
| High | `pendingQuestion` 未落到 SQLite schema | 追问恢复和多轮接续无法稳定持久化 |
| Medium | 工具白名单与前缀缓存策略冲突 | 安全和缓存率之间口径不清 |
| Medium | trace 默认记录模型原始输出冲突 | 可能泄露 reasoning/raw response 或违反日志策略 |
| Medium | Result status 枚举不统一 | WebUI 和 API 状态判断会分裂 |
| Low | search mock 默认值不一致 | dev/test/prod 行为不清晰 |
| Low | todo 与 pendingItems 同步规则不够硬 | final 校验可能误判任务完成状态 |

## 3. High: judgement action 集合不一致

### 现状

`configs/config.md` 默认只允许：

```yaml
parser:
  allowed_actions:
    - final
    - tool_call
```

但 `runtime/agent_loop/judgement.md` 将 judgement 定义为：

```ts
type AgentJudgement =
  | { type: "final"; ... }
  | { type: "tool_call"; ... }
  | { type: "ask_user"; ... }
  | { type: "stop"; ... };
```

`runtime/agent_loop/result.md` 又要求 Result 支持：

```ts
"completed" | "need_user_input" | "stopped" | "failed"
```

### 问题

如果实现严格读取 `parser.allowed_actions`，LLM 输出 `ask_user` 或 `stop` 会被 parser 或 validator 拒绝。

这会直接破坏：

- 缺参数追问。
- 高风险动作确认。
- 预算停止。
- 工具连续失败停止。
- 不支持请求停止。

### 建议统一方案

默认 action 集合改为：

```yaml
parser:
  allowed_actions:
    - final
    - tool_call
    - ask_user
    - stop
```

MVP 如果只实现 `final/tool_call`，也应在文档中明确：

```text
MVP-0 只支持 final/tool_call。
MVP-1 必须支持 ask_user/stop。
```

当前需求已经明确要支持追问、异常处理和最大轮次停止，因此推荐直接默认支持四类 action。

## 4. High: tool_call 数据结构不一致

### 现状

`judgement.md` 使用扁平结构：

```ts
{
  type: "tool_call";
  tool: string;
  arguments: Record<string, unknown>;
  reason: string;
  expected_observation: string;
}
```

`function calling.md` 和 `provider/deepseek.md` 使用嵌套结构：

```ts
{
  type: "tool_call";
  toolCall: {
    id: string;
    name: string;
    arguments: Record<string, unknown>;
  };
}
```

### 问题

这会导致这些模块对不上：

- `DecisionParser`
- `PolicyGuard`
- `ToolExecutor`
- `StateUpdater`
- `TraceLogger`
- 测试 fixture
- Provider adapter

例如 executor 如果读取 `decision.toolCall.name`，但 parser 输出的是 `decision.tool`，会直接运行失败。

### 建议统一方案

统一内部标准结构为扁平结构，Provider adapter 负责把外部协议转成内部结构：

```ts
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
      reason: string;
      message: string;
    };
```

DeepSeek 原生 tool call 映射：

```ts
return {
  type: "tool_call",
  tool_call_id: first.id,
  tool: first.name,
  arguments: parseJsonObject(first.argumentsText),
};
```

如果希望保留嵌套结构，也可以反过来统一为 `toolCall`，但必须全项目统一。

## 5. High: pendingQuestion 未持久化

### 现状

`input.md` 的 `AgentSession` 设计包含：

```ts
pendingQuestion?: string;
```

WebUI 也要求使用 `pendingQuestion` 判断追问接续：

```text
need_user_input 是续接原任务，不是新任务。
```

测试文档也要求：

```text
session.pendingQuestion 被保存。
```

但 `sessions/data/sqlite.md` 的 `agent_sessions` 表没有 `pending_question` 或相关字段。

### 问题

如果后端重启或 session 从 SQLite 恢复，无法判断下一次用户输入是否是在回答上一轮追问。

会影响：

- `ask_user -> clarification_reply -> continue`
- 多窗口追问隔离
- WebUI 输入框状态恢复
- 测试中 `session.pendingQuestion` 断言

### 建议统一方案

在 `agent_sessions` 增加字段：

```sql
ALTER TABLE agent_sessions ADD COLUMN pending_question_json TEXT;
ALTER TABLE agent_sessions ADD COLUMN pending_run_id TEXT;
```

推荐结构：

```json
{
  "question": "你要把待办记到哪一天？",
  "missingInformation": ["todo_date"],
  "sourceRunId": "run_001",
  "sourceStep": 2,
  "createdAt": "2026-07-05T22:10:00+08:00"
}
```

完成追问后清空：

```sql
UPDATE agent_sessions
SET pending_question_json = NULL,
    pending_run_id = NULL,
    updated_at = CURRENT_TIMESTAMP
WHERE session_pk = ?;
```

如果后续追问复杂，可以升级为独立表：

```sql
session_pending_questions (
  question_pk,
  session_pk,
  run_pk,
  step_pk,
  question,
  missing_information_json,
  status,
  created_at,
  answered_at
)
```

MVP 用 `pending_question_json` 足够。

## 6. Medium: 工具白名单与前缀缓存策略冲突

### 现状

`config.md` 说：

```text
tools.enabled 是工具白名单，LLM 只能调用白名单内工具。
```

`function calling.md` 说：

```text
exposeDisabledTools = false
禁用工具不暴露给模型。
```

但 `context_cache.md` 为了提高前缀缓存率，建议：

```text
默认所有基础工具都出现在静态工具上下文里。
Runtime 用 policy guard 决定是否允许执行。
```

### 问题

这在安全和缓存上是两个不同策略：

- 只暴露启用工具：安全、精确，但缓存分裂。
- 暴露公共工具包：缓存稳定，但可能暴露当前不可用工具。

如果文档不统一，实现者不知道到底应该把禁用工具给不给 LLM 看。

### 建议统一方案

拆成两个概念：

```yaml
tools:
  exposed:
    - calculator
    - search
    - todo
  enabled:
    - calculator
    - search
    - todo
  expose_disabled_tools: false
```

规则：

- `exposed`：进入 LLM tool schema 的工具。
- `enabled`：Runtime 允许执行的工具。
- 默认 `exposed == enabled`。
- 只有在明确启用 `cache_friendly_common_tool_prefix` 时，才允许公共工具包常驻前缀。
- 敏感工具永远不能仅为了缓存暴露给 LLM。

MVP 推荐：

```text
calculator/search/todo 都是公共基础工具，默认 exposed == enabled。
暂不支持每用户不同工具白名单。
```

这样先避免冲突。

## 7. Medium: trace 是否默认记录模型原始输出冲突

### 现状

`config.md` 默认：

```yaml
trace:
  include_model_output: true
```

但 `extra/logs/README.md` 说：

```text
模型 raw response 默认不记录。
```

`provider/deepseek.md` 也说：

```text
可以按本地调试配置记录完整 raw response，但必须默认关闭，并做脱敏。
```

### 问题

模型原始输出可能包含：

- reasoning content
- 用户隐私原文
- 工具参数
- provider raw response
- 不该展示的内部信息

默认记录会和安全、日志脱敏策略冲突。

### 建议统一方案

把默认配置改成：

```yaml
trace:
  include_model_output: false
  include_model_output_summary: true
  include_tool_result: true
  redact_secrets: true
```

本地调试可以显式开启：

```yaml
trace:
  include_model_output: true
  include_raw_provider_response: true
```

但必须满足：

- 只允许 local/dev profile。
- 默认脱敏。
- 不进入 WebUI 普通用户视图。
- 不进入 LLM context。

## 8. Medium: Result status 枚举不统一

### 现状

`concept/README.md` 提到：

```text
completed
need_user_input
stopped_by_budget
failed
blocked
```

`result.md` 正式类型是：

```ts
"completed" | "need_user_input" | "stopped" | "failed"
```

WebUI 状态表里有：

```text
blocked
```

但 WebUI MVP 又说只展示：

```text
completed / need_user_input / stopped / failed
```

### 问题

API、WebUI、测试用例如果使用不同状态枚举，会导致：

- 前端状态分支不一致。
- 测试 fixture 写法不一致。
- `blocked` 和 `stopped` 关系不清。
- `stopped_by_budget` 与 `stopReason` 重复。

### 建议统一方案

Result status 统一为四类：

```ts
type AgentResultStatus =
  | "completed"
  | "need_user_input"
  | "stopped"
  | "failed";
```

预算、阻塞、安全拒绝等都用 `stopReason` 表达：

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
  | "tool_repeated_failure"
  | "invalid_model_output"
  | "internal_error";
```

映射：

| 原概念 | 统一表达 |
| --- | --- |
| `stopped_by_budget` | `status=stopped`, `stopReason=max_steps_exceeded/max_tool_calls_exceeded/max_runtime_exceeded` |
| `blocked` | `status=stopped`, `stopReason=blocked` |

## 9. Low: search mock 默认值不一致

### 现状

`search.md` 工具设计默认：

```yaml
tools:
  search:
    mock: false
```

`config.md` 默认：

```yaml
tools:
  search:
    mock: true
```

`search.md` 后面又说明：

```text
由于 DuckDuckGo 免费方案不保证稳定，测试默认应该使用 mock。
```

### 问题

不同环境应该有不同默认值，但当前文档没有显式分 profile。

### 建议统一方案

引入配置 profile：

```yaml
profiles:
  dev:
    tools:
      search:
        mock: true
  test:
    tools:
      search:
        mock: true
  prod:
    tools:
      search:
        mock: false
        provider: duckduckgo
        mode: html_search
```

文档口径：

```text
测试默认 mock=true。
生产默认 mock=false。
MVP 本地开发默认 mock=true，避免依赖外部网络稳定性。
```

## 10. Low: todo 与 pendingItems 同步规则不够硬

### 现状

`result.md` 校验 final answer 时依赖：

```ts
state.pendingItems
```

SQLite 设计有：

```text
session_pending_items
```

Todo 工具又有独立表：

```text
todo_items
```

但 `todo.md` 只说：

```text
如果系统已有 session_pending_items，可以同步。
```

### 问题

如果实现时漏同步：

- todo 已创建，但 `pendingItems` 仍 pending，ResultBuilder 会拒绝 completed。
- todo 创建失败，但 `pendingItems` 被误标完成，final answer 可能虚假完成。
- `todo_items` 与 `session_pending_items` 状态分裂。

### 建议统一方案

二选一：

#### 方案 A：todo_items 是唯一事实源

`pendingItems` 从 `todo_items` 查询和派生。

优点：

- 避免重复存储。
- todo 状态就是任务状态。

缺点：

- `pendingItems` 不能表达非 todo 的任务步骤，例如“先 search 后 todo”。

#### 方案 B：强制同事务同步

保留 `session_pending_items`，但规定 todo 写入时必须同步。

```text
todo.create 成功
  -> insert todo_items
  -> insert/update session_pending_items

todo.complete 成功
  -> update todo_items
  -> update session_pending_items

todo.delete 成功
  -> soft delete todo_items
  -> mark session_pending_items cancelled
```

MVP 推荐方案 B，因为 `pendingItems` 还要表达 agent loop 的非 todo 步骤。

## 11. 建议修复顺序

### P0: 先修实现契约

1. 统一 `AgentJudgement` schema。
2. 统一 `tool_call` 内部结构。
3. 修改 `parser.allowed_actions` 默认值。
4. 补 SQLite `pending_question_json`。

### P1: 再修运行策略

1. 统一 tools exposed/enabled 策略。
2. 统一 trace raw model output 默认值。
3. 统一 Result status 和 stopReason。

### P2: 最后修 profile 和同步细节

1. 增加 dev/test/prod profile。
2. 明确 search mock 默认值。
3. 明确 todo 与 pendingItems 同事务同步。

## 12. 推荐统一后的核心契约

### 12.1 AgentJudgement

```ts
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
      reason: string;
      message: string;
    };
```

### 12.2 AgentResult

```ts
type AgentResult = {
  status: "completed" | "need_user_input" | "stopped" | "failed";
  answer?: string;
  question?: string;
  message?: string;
  missingInformation?: string[];
  stopReason: string;
  traceId: string;
  usage: {
    steps: number;
    toolCalls: number;
    elapsedMs: number;
  };
};
```

### 12.3 默认配置

```yaml
parser:
  allowed_actions:
    - final
    - tool_call
    - ask_user
    - stop

tools:
  exposed:
    - calculator
    - search
    - todo
  enabled:
    - calculator
    - search
    - todo
  expose_disabled_tools: false

trace:
  include_model_output: false
  include_model_output_summary: true
  include_tool_result: true
  redact_secrets: true
```

### 12.4 SQLite session 追问字段

```sql
ALTER TABLE agent_sessions ADD COLUMN pending_question_json TEXT;
ALTER TABLE agent_sessions ADD COLUMN pending_run_id TEXT;
```

## 13. 总结

当前设计没有方向性冲突，主要是文档在不同阶段分别推进后留下的接口不一致。

最需要尽快统一的是：

```text
AgentJudgement schema
Tool call schema
Pending question persistence
Result status enum
Tools exposed/enabled policy
Trace raw output default
```

这些统一后，后续实现 `ModelClient -> DecisionParser -> PolicyGuard -> ToolExecutor -> ResultBuilder -> SessionStore` 会顺很多，测试 fixture 也能稳定下来。
