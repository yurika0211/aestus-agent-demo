# Agent 设计冲突统一解决方案

本文档给出 `docs/conflict/README.md` 中冲突项的最终统一方案。它不是问题清单，而是后续实现和文档修正时应采用的目标契约。

一句话概括：

```text
统一 AgentJudgement、AgentResult、Tool 暴露策略、Session 持久化和 Trace 默认策略，让 Runtime、Provider、WebUI、Test 使用同一套契约。
```

## 1. 解决原则

本次优化按以下原则收敛：

- 以 Runtime 内部契约为准，Provider 只做协议适配。
- 以 `Result.status` 四状态为准，细分原因放到 `stopReason`。
- 以 session 持久化为准，追问状态必须能跨进程恢复。
- 以安全默认值为准，raw response、reasoning content 默认不记录。
- 以 MVP 可实现为准，不提前引入复杂多租户工具权限。
- 以测试可断言为准，所有关键状态都要结构化。

## 2. 最终统一架构

统一后的主链路：

```text
UserInput
  -> SessionStore.resolve(userId, sessionId)
  -> ContextBuilder.build()
  -> ModelClient.generate()
  -> DecisionParser.parse()
  -> JudgementValidator.validate()
  -> PolicyGuard.check()
  -> ToolExecutor.run()
  -> StateUpdater.applyObservation()
  -> ResultBuilder.build()
  -> SessionStore.persist()
```

关键边界：

- `ModelClient` 返回 provider 原始响应或标准模型响应。
- `DecisionParser` 输出统一的 `AgentJudgement`。
- `PolicyGuard` 只接受统一后的 `AgentJudgement`。
- `ToolExecutor` 只接受统一后的 `ToolCallJudgement`。
- `ResultBuilder` 只输出统一的 `AgentResult`。
- `SessionStore` 负责持久化 message、run、step、tool call、pending question 和 summary。

## 3. 统一 AgentJudgement

### 3.1 最终类型

项目内部统一使用扁平结构，不再使用 `toolCall.name` 作为 Runtime 内部标准。

```ts
type AgentJudgement =
  | FinalJudgement
  | ToolCallJudgement
  | AskUserJudgement
  | StopJudgement;

type FinalJudgement = {
  type: "final";
  answer: string;
  confidence?: "low" | "medium" | "high";
  completion_reason?: string;
};

type ToolCallJudgement = {
  type: "tool_call";
  tool_call_id?: string;
  tool: string;
  arguments: Record<string, unknown>;
  reason?: string;
  expected_observation?: string;
};

type AskUserJudgement = {
  type: "ask_user";
  question: string;
  missing_information: string[];
  reason?: string;
};

type StopJudgement = {
  type: "stop";
  reason: StopReason;
  message: string;
};
```

### 3.2 统一理由

选择扁平结构的原因：

- 与 `judgement.md` 中 LLM JSON action 更一致。
- 测试 fixture 更短，更容易断言。
- `PolicyGuard` 和 `ToolExecutor` 读取字段更直接。
- Provider 的原生 tool call 可以在 adapter 层映射。

### 3.3 Provider 映射规则

DeepSeek / OpenAI 等 provider 原生 tool call 统一映射为：

```ts
function mapProviderToolCall(call: ProviderToolCall): ToolCallJudgement {
  return {
    type: "tool_call",
    tool_call_id: call.id,
    tool: call.name,
    arguments: parseJsonObject(call.argumentsText),
  };
}
```

Provider adapter 不允许直接把 provider 原始 tool call 结构透传给 `ToolExecutor`。

## 4. 统一 allowed_actions

### 4.1 默认配置

默认支持四类 action：

```yaml
parser:
  allowed_actions:
    - final
    - tool_call
    - ask_user
    - stop
```

### 4.2 执行规则

| action | Runtime 行为 |
| --- | --- |
| `final` | 进入 ResultBuilder，校验后输出 `completed` |
| `tool_call` | 进入 PolicyGuard 和 ToolExecutor |
| `ask_user` | 保存 pending question，输出 `need_user_input` |
| `stop` | 输出 `stopped` 或 `failed`，取决于 reason |

### 4.3 MVP 说明

当前需求已经包含追问、异常处理、最大轮次限制，因此 MVP 应直接支持四类 action。

不要再把 `ask_user` 和 `stop` 视为后续增强。

## 5. 统一 AgentResult

### 5.1 最终类型

Result status 只保留四类：

```ts
type AgentResultStatus =
  | "completed"
  | "need_user_input"
  | "stopped"
  | "failed";

type AgentResult = {
  status: AgentResultStatus;
  answer?: string;
  question?: string;
  message?: string;
  missingInformation?: string[];
  stopReason: StopReason;
  traceId: string;
  usage: AgentUsage;
};

type AgentUsage = {
  steps: number;
  toolCalls: number;
  elapsedMs: number;
  inputTokens?: number;
  outputTokens?: number;
  cachedInputTokens?: number;
};
```

### 5.2 StopReason

所有细分终止原因放到 `stopReason`：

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
```

### 5.3 状态映射

| 场景 | status | stopReason |
| --- | --- | --- |
| 正常最终回答 | `completed` | `final_answer` |
| 等待用户补充 | `need_user_input` | `waiting_user` |
| 达到 step 上限 | `stopped` | `max_steps_exceeded` |
| 达到工具调用上限 | `stopped` | `max_tool_calls_exceeded` |
| 上下文无法压缩 | `stopped` 或 `failed` | `context_limit_exceeded` |
| 缺外部条件 | `stopped` | `blocked` |
| 安全策略拒绝 | `stopped` | `unsafe_action` |
| 工具连续失败 | `failed` | `tool_repeated_failure` |
| 模型输出无法解析 | `failed` | `invalid_model_output` |
| 存储失败 | `failed` | `storage_error` |

### 5.4 删除独立 blocked status

`blocked` 不再作为 `status`，统一表达为：

```json
{
  "status": "stopped",
  "stopReason": "blocked",
  "message": "缺少必要外部条件，当前无法继续。"
}
```

## 6. 统一 pendingQuestion 持久化

### 6.1 SQLite 字段

在 `agent_sessions` 增加：

```sql
ALTER TABLE agent_sessions ADD COLUMN pending_question_json TEXT;
ALTER TABLE agent_sessions ADD COLUMN pending_run_id TEXT;
```

新建库时，推荐直接写入主表 DDL：

```sql
CREATE TABLE IF NOT EXISTS agent_sessions (
  session_pk INTEGER PRIMARY KEY AUTOINCREMENT,
  session_id TEXT NOT NULL,
  user_id TEXT NOT NULL,
  title TEXT,
  status TEXT NOT NULL DEFAULT 'active',
  summary TEXT,
  pending_question_json TEXT,
  pending_run_id TEXT,
  metadata_json TEXT,
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  last_active_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  expires_at TEXT,
  deleted_at TEXT,

  CHECK (status IN ('active', 'archived', 'expired', 'deleted')),
  CHECK (metadata_json IS NULL OR json_valid(metadata_json)),
  CHECK (pending_question_json IS NULL OR json_valid(pending_question_json)),
  UNIQUE (user_id, session_id)
);
```

### 6.2 PendingQuestion 结构

```ts
type PendingQuestion = {
  question: string;
  missingInformation: string[];
  sourceRunId: string;
  sourceStep: number;
  originalGoal?: AgentGoal;
  createdAt: string;
};
```

JSON 示例：

```json
{
  "question": "你要把待办记到哪一天？",
  "missingInformation": ["todo_date"],
  "sourceRunId": "run_001",
  "sourceStep": 2,
  "createdAt": "2026-07-05T22:10:00+08:00"
}
```

### 6.3 写入规则

当 judgement 为 `ask_user`：

```sql
UPDATE agent_sessions
SET
  pending_question_json = ?,
  pending_run_id = ?,
  updated_at = CURRENT_TIMESTAMP,
  last_active_at = CURRENT_TIMESTAMP
WHERE session_pk = ?;
```

同时 `agent_runs.status` 更新为：

```text
need_user_input
```

### 6.4 清理规则

当用户回复 pending question 并成功合并到原任务：

```sql
UPDATE agent_sessions
SET
  pending_question_json = NULL,
  pending_run_id = NULL,
  updated_at = CURRENT_TIMESTAMP,
  last_active_at = CURRENT_TIMESTAMP
WHERE session_pk = ?;
```

### 6.5 输入识别规则

收到用户输入时：

```text
1. resolve session
2. 如果 pending_question_json 不为空：
   - 标记当前输入为 clarification_reply
   - 合并到 originalGoal 或 current goal
   - 清空 pending question
3. 如果为空：
   - 按新 turn 解析
```

## 7. 统一工具暴露策略

### 7.1 配置结构

将工具配置拆成 `exposed` 和 `enabled`：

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
  allow_parallel: false
  default_timeout_ms: 5000
  max_retries: 1
```

### 7.2 字段含义

| 字段 | 含义 |
| --- | --- |
| `tools.exposed` | 暴露给 LLM 的工具 schema |
| `tools.enabled` | Runtime 允许执行的工具 |
| `tools.expose_disabled_tools` | 是否允许把禁用工具也暴露给模型 |

### 7.3 MVP 规则

MVP 阶段：

```text
tools.exposed == tools.enabled == ["calculator", "search", "todo"]
```

暂不支持每用户不同工具白名单。

这样既能：

- 保持工具前缀稳定。
- 避免暴露禁用工具。
- 简化 ToolRegistry 和 PolicyGuard。

### 7.4 后续缓存优化规则

如果未来为了前缀缓存使用公共工具包：

```yaml
context_cache:
  cache_common_tool_prefix: true
```

则必须满足：

- 只允许公共低风险工具进入公共前缀。
- 敏感工具不能进入公共前缀。
- 执行前仍必须检查 `tools.enabled`。
- WebUI 只能展示当前 enabled 工具。

## 8. 统一 Trace 默认策略

### 8.1 默认配置

```yaml
trace:
  enabled: true
  log_level: info
  include_model_output: false
  include_model_output_summary: true
  include_raw_provider_response: false
  include_tool_result: true
  include_tool_result_summary: true
  redact_secrets: true
```

### 8.2 记录规则

默认记录：

- step index
- action type
- tool name
- tool arguments summary
- tool result summary
- token usage
- cached input tokens
- duration
- stop reason
- error code

默认不记录：

- provider raw response
- full reasoning content
- system prompt 完整文本
- API key
- Authorization header
- 用户隐私长文本
- 完整工具大结果

### 8.3 本地调试例外

本地调试可以显式开启：

```yaml
profile: dev

trace:
  include_model_output: true
  include_raw_provider_response: true
```

限制：

- 只能 dev/local 使用。
- 必须脱敏。
- 不进入普通 WebUI。
- 不进入 LLM context。

## 9. 统一 Search Profile

### 9.1 Profile 配置

```yaml
profiles:
  dev:
    tools:
      search:
        enabled: true
        mock: true
        top_k: 5
        timeout_ms: 3000

  test:
    tools:
      search:
        enabled: true
        mock: true
        fixture_path: ./tests/fixtures/search

  prod:
    tools:
      search:
        enabled: true
        mock: false
        provider: duckduckgo
        mode: html_search
        top_k: 5
        timeout_ms: 5000
```

### 9.2 口径

统一说明：

```text
测试默认 mock=true。
本地 MVP 默认 mock=true。
生产默认 mock=false，但 DuckDuckGo 免费方案不承诺稳定 SLA。
```

## 10. 统一 Todo 与 PendingItems 同步

### 10.1 最终方案

MVP 采用：

```text
todo_items 保存用户待办事实。
session_pending_items 保存 Agent 当前任务的待处理步骤。
两者在 todo 工具写入时强制同事务同步。
```

### 10.2 同步规则

| Todo action | todo_items | session_pending_items |
| --- | --- | --- |
| `create` | insert todo | insert 或 complete 对应“创建待办”步骤 |
| `complete` | status = completed | 对应 item status = completed |
| `delete` | deleted_at = now | 对应 item status = cancelled |
| `update` | update todo | 如影响任务条件，同步 description/status |
| `list` | read only | 不修改 |
| `get` | read only | 不修改 |

### 10.3 事务要求

写入型 action 必须在一个事务中完成：

```text
BEGIN
  update/insert todo_items
  update session_pending_items
  insert tool_calls observation
COMMIT
```

如果任一步失败，整次 todo action 返回 failed observation。

### 10.4 Result 校验来源

ResultBuilder 校验完成状态时读取：

- `state.pendingItems`
- 最近 `todo` observation
- `session_pending_items`

如果三者冲突，以最新工具 observation 和数据库事务结果为准。

## 11. 统一 Context Cache 布局

上下文缓存策略保持，但要与工具暴露策略兼容。

最终拼接顺序：

```text
L0 Global Static Rules
L1 Response Schema
L2 Exposed Tool Schemas
L3 Session Summary / Known Facts / Pending Items
L4 Recent Messages
L5 Last Observation / Current User Message / Runtime Limits
```

关键规则：

- `tools.exposed` 决定 L2 工具 schema。
- 当前用户输入永远放在动态后缀。
- `sessionId`、`userId` 不进入 L0-L2。
- pending question 属于 session context，不进入全局静态前缀。
- static prefix hash 只基于 L0-L2。

## 12. 统一 SQLite 最小迁移

### 12.1 Migration v2

```sql
BEGIN;

ALTER TABLE agent_sessions ADD COLUMN pending_question_json TEXT;
ALTER TABLE agent_sessions ADD COLUMN pending_run_id TEXT;

CREATE INDEX IF NOT EXISTS idx_agent_sessions_pending_question
ON agent_sessions (user_id, pending_run_id)
WHERE pending_question_json IS NOT NULL AND deleted_at IS NULL;

INSERT INTO schema_migrations (version, name)
VALUES (2, 'add_pending_question_to_sessions');

COMMIT;
```

注意：

- SQLite 不支持直接给已有表追加 `CHECK (json_valid(...))`，新建库 DDL 可以加，迁移库在应用层校验 JSON。
- 如果 SQLite 版本支持更复杂迁移，也可以重建表加 CHECK。

### 12.2 新建库 DDL 要求

新建库的 `agent_sessions` 必须直接包含：

```sql
pending_question_json TEXT,
pending_run_id TEXT,
CHECK (pending_question_json IS NULL OR json_valid(pending_question_json))
```

## 13. 需要同步修改的文档

| 文档 | 修改点 |
| --- | --- |
| `docs/configs/config.md` | `allowed_actions` 加 `ask_user/stop`；trace 默认 raw output 改 false；tools 拆 exposed/enabled；增加 profiles |
| `docs/runtime/agent_loop/judgement.md` | 确认 `AgentJudgement` 扁平结构为唯一内部结构 |
| `docs/runtime/agent_loop/function calling.md` | 将 `toolCall.name` 改为 `tool`；补 `tool_call_id` |
| `docs/provider/deepseek.md` | Provider adapter 映射到统一 `ToolCallJudgement` |
| `docs/runtime/agent_loop/result.md` | 明确四类 status；`blocked` 进入 stopReason |
| `docs/runtime/agent_loop/concept/README.md` | 移除 `stopped_by_budget` 独立 status，改为 `stopped + stopReason` |
| `docs/UI/WEBUI/README.md` | 移除独立 `blocked` 状态，改为 stopped 展示 |
| `docs/sessions/data/sqlite.md` | 增加 pending question 字段和迁移 |
| `docs/runtime/tools/todo.md` | 将 session_pending_items 同步从“可以”改为“必须” |
| `docs/runtime/tools/search.md` | 明确 dev/test/prod profile 下 mock 默认值 |
| `docs/tests/README.md` | 更新 fixture schema 和断言字段 |

## 14. 实现落地顺序

### P0: 契约统一

1. 定义 `AgentJudgement` 类型。
2. 定义 `AgentResult` 类型。
3. 修改 `DecisionParser` 输出统一结构。
4. 修改 `ToolExecutor` 接收统一 `ToolCallJudgement`。
5. 修改测试 fixture。

### P1: Session 持久化

1. 增加 SQLite migration v2。
2. `ask_user` 时写入 `pending_question_json`。
3. 用户回复后识别并清空 pending question。
4. 补多 session 追问隔离测试。

### P2: 配置与策略

1. 更新 config 默认值。
2. 实现 `tools.exposed` 和 `tools.enabled`。
3. trace raw output 默认关闭。
4. search profile 生效。

### P3: Todo 同步

1. todo write action 加事务。
2. 同步 `session_pending_items`。
3. ResultBuilder 增加数据库状态交叉校验。

## 15. 验收标准

### 15.1 Schema 验收

- `ask_user` 不会被 parser 默认拒绝。
- `stop` 不会被 parser 默认拒绝。
- Provider 原生 tool call 能映射为统一 `ToolCallJudgement`。
- 测试 fixture 中只出现一种 tool call 结构。

### 15.2 Session 验收

- `need_user_input` 后，SQLite 中能看到 `pending_question_json`。
- 用户回复后，pending question 被清空。
- 同一用户两个 session 的 pending question 不串。
- 重启后仍能恢复 pending question。

### 15.3 Result 验收

- API 只返回四类 status。
- `blocked` 只作为 `stopReason` 出现。
- budget 停止返回 `status=stopped`。
- failed 不会被伪装成 completed。

### 15.4 Trace 验收

- 默认 trace 不包含 provider raw response。
- 默认 trace 不包含 full reasoning content。
- trace 中有 judgement/action/observation summary。
- dev profile 显式开启 raw output 时必须脱敏。

### 15.5 Tool 验收

- LLM 只能看到 `tools.exposed` 中的工具。
- Runtime 只能执行 `tools.enabled` 中的工具。
- todo create/complete/delete 与 `session_pending_items` 同步。
- search 在 test profile 下使用 mock。

## 16. 推荐最终配置样例

```yaml
profile: dev

agent:
  max_steps: 10
  max_tool_calls: 5
  max_consecutive_errors: 3
  max_runtime_ms: 60000
  stop_on_tool_error: false

parser:
  require_structured_output: true
  allowed_actions:
    - final
    - tool_call
    - ask_user
    - stop
  max_repair_attempts: 1
  expose_thought_to_user: false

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
  allow_parallel: false
  default_timeout_ms: 5000
  max_retries: 1

trace:
  enabled: true
  log_level: info
  include_model_output: false
  include_model_output_summary: true
  include_raw_provider_response: false
  include_tool_result: true
  include_tool_result_summary: true
  redact_secrets: true

context:
  max_messages: 20
  max_tokens: 8000
  keep_recent_turns: 5
  compress_threshold: 0.8
  include_agent_thought: false
  tool_result_max_chars: 4000

session:
  store_type: sqlite
  sqlite_path: ./data/aestus_agent.db
  ttl_seconds: 86400

profiles:
  dev:
    tools:
      search:
        mock: true
  test:
    tools:
      search:
        mock: true
        fixture_path: ./tests/fixtures/search
  prod:
    tools:
      search:
        mock: false
        provider: duckduckgo
        mode: html_search
```

## 17. 总结

本方案的核心决策是：

- `AgentJudgement` 用扁平结构。
- 默认支持 `final/tool_call/ask_user/stop` 四类 action。
- `AgentResult.status` 只保留四类，细分原因进入 `stopReason`。
- `pendingQuestion` 必须持久化到 SQLite。
- 工具配置拆成 `exposed` 和 `enabled`。
- trace 默认不记录模型 raw output。
- search 默认值按 profile 区分。
- todo 写入必须同步 `session_pending_items`。

这些决策统一后，Agent Runtime 的实现路径会变得明确，后续代码、测试、WebUI 和 Provider 适配都可以围绕同一套结构推进。
