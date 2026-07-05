# SQLite 会话持久化设计

本文档设计 Agent Runtime 使用 SQLite 持久化会话内容时的数据表结构和会话隔离方案。

一句话概括：

```text
会话隔离靠 user_id + session_id 定位会话，所有消息、运行记录、工具调用和上下文摘要都通过 session_pk 归属到唯一会话。
```

## 1. 设计目标

当前 Agent 系统需要支持：

- 同一用户打开多个窗口，每个窗口是独立 session。
- 用户可以随时回到某个窗口继续聊。
- Agent 能恢复该 session 的历史消息、摘要、已知事实和待处理事项。
- Agent loop 的工具调用、judgement、observation 要能 trace。
- context 过长时可以用摘要恢复，而不是加载全部历史。
- SQLite 作为本地持久化存储。

非目标：

- 不做复杂多租户权限系统。
- 不做分布式数据库设计。
- 不做长期向量记忆。
- 不把 trace 全量塞回 LLM context。

## 2. 核心隔离模型

会话隔离的关键是：

```text
session_key = user_id + session_id
```

示例：

```text
用户 A / 窗口 1 -> user_id = user_a, session_id = window_1
用户 A / 窗口 2 -> user_id = user_a, session_id = window_2
```

这两个 session 在数据库中是两行不同的 `agent_sessions`，拥有不同的内部主键 `session_pk`。

所有子表都通过 `session_pk` 关联：

```text
agent_sessions.session_pk
  -> session_messages.session_pk
  -> agent_runs.session_pk
  -> agent_steps.session_pk
  -> tool_calls.session_pk
  -> session_facts.session_pk
  -> session_pending_items.session_pk
  -> context_snapshots.session_pk
```

运行时读取 context 时必须先解析 session：

```sql
SELECT session_pk
FROM agent_sessions
WHERE user_id = ? AND session_id = ? AND deleted_at IS NULL;
```

后续所有查询都使用这个 `session_pk`，不允许只按 `user_id` 查询消息。

## 3. 表结构总览

推荐表：

| 表 | 用途 |
| --- | --- |
| `agent_sessions` | 会话主表，一个窗口一个 session |
| `session_messages` | 用户、Agent、工具消息的对话历史 |
| `agent_runs` | 一次用户输入触发的一次 agent loop |
| `agent_steps` | agent loop 中每一步 judgement/action |
| `tool_calls` | 工具调用和 observation |
| `session_facts` | session 内已确认事实、偏好、约束 |
| `session_pending_items` | session 内未完成事项 |
| `context_snapshots` | 可选，记录某次 LLM 调用的上下文摘要 |
| `schema_migrations` | 数据库 schema 版本 |

MVP 必须实现：

- `agent_sessions`
- `session_messages`
- `agent_runs`
- `agent_steps`
- `tool_calls`

建议实现：

- `session_facts`
- `session_pending_items`

可选实现：

- `context_snapshots`
- `schema_migrations`

## 4. SQLite 基础设置

建议启用：

```sql
PRAGMA foreign_keys = ON;
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA busy_timeout = 5000;
```

说明：

- `foreign_keys = ON`：保证子表不会引用不存在的 session。
- `journal_mode = WAL`：提升读写并发体验。
- `synchronous = NORMAL`：在本地开发场景下平衡性能和可靠性。
- `busy_timeout = 5000`：避免短时间写锁冲突直接失败。

SQLite 适合本地单进程或轻并发场景。若后续有多实例部署，应迁移到 PostgreSQL 这类服务端数据库。

## 5. agent_sessions

`agent_sessions` 是会话主表。每个用户窗口对应一条记录。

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

字段说明：

| 字段 | 说明 |
| --- | --- |
| `session_pk` | 内部主键，所有子表使用它关联 |
| `session_id` | 前端窗口或客户端传入的会话 ID |
| `user_id` | 用户 ID，应来自认证层 |
| `title` | 会话标题，可选 |
| `status` | 会话状态 |
| `summary` | session 级摘要，用于 context 压缩 |
| `pending_question_json` | 当前等待用户回答的问题，`need_user_input` 后写入 |
| `pending_run_id` | 产生 pending question 的 run id |
| `metadata_json` | 客户端、语言、时区等元信息 |
| `last_active_at` | 最近活跃时间 |
| `expires_at` | 会话过期时间 |
| `deleted_at` | 软删除时间 |

索引：

```sql
CREATE INDEX IF NOT EXISTS idx_agent_sessions_user_active
ON agent_sessions (user_id, last_active_at DESC)
WHERE deleted_at IS NULL;

CREATE INDEX IF NOT EXISTS idx_agent_sessions_expire
ON agent_sessions (expires_at)
WHERE expires_at IS NOT NULL AND deleted_at IS NULL;

CREATE INDEX IF NOT EXISTS idx_agent_sessions_pending_question
ON agent_sessions (user_id, pending_run_id)
WHERE pending_question_json IS NOT NULL AND deleted_at IS NULL;
```

会话隔离要求：

- 读取 session 必须带 `user_id` 和 `session_id`。
- `user_id` 必须来自服务端认证结果，不信任客户端 body。
- `session_id` 只能定位当前用户下的 session，不能跨用户查询。

## 6. session_messages

`session_messages` 保存对话历史。它是恢复 conversation context 的主要来源。

```sql
CREATE TABLE IF NOT EXISTS session_messages (
  message_pk INTEGER PRIMARY KEY AUTOINCREMENT,
  message_id TEXT NOT NULL,
  session_pk INTEGER NOT NULL,
  run_id TEXT,
  turn_index INTEGER NOT NULL,
  role TEXT NOT NULL,
  name TEXT,
  content TEXT NOT NULL,
  content_json TEXT,
  visibility TEXT NOT NULL DEFAULT 'context',
  token_count INTEGER,
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (session_pk) REFERENCES agent_sessions(session_pk) ON DELETE CASCADE,
  CHECK (role IN ('user', 'assistant', 'tool', 'system')),
  CHECK (visibility IN ('context', 'trace_only', 'hidden')),
  CHECK (content_json IS NULL OR json_valid(content_json)),
  UNIQUE (session_pk, message_id),
  UNIQUE (session_pk, turn_index, role, message_id)
);
```

字段说明：

| 字段 | 说明 |
| --- | --- |
| `message_id` | 外部稳定 ID，便于 trace 对齐 |
| `session_pk` | 所属 session |
| `run_id` | 所属 agent run，可为空 |
| `turn_index` | 当前 session 内第几轮 |
| `role` | `user`、`assistant`、`tool`、`system` |
| `name` | 工具名或系统消息名 |
| `content` | 文本内容 |
| `content_json` | 结构化内容，可选 |
| `visibility` | 是否进入 context |
| `token_count` | 可选 token 统计 |

索引：

```sql
CREATE INDEX IF NOT EXISTS idx_session_messages_recent
ON session_messages (session_pk, message_pk DESC);

CREATE INDEX IF NOT EXISTS idx_session_messages_run
ON session_messages (session_pk, run_id);

CREATE INDEX IF NOT EXISTS idx_session_messages_context
ON session_messages (session_pk, visibility, message_pk DESC);
```

读取最近消息：

```sql
SELECT role, name, content, content_json, created_at
FROM session_messages
WHERE session_pk = ?
  AND visibility = 'context'
ORDER BY message_pk DESC
LIMIT ?;
```

注意读取后需要在应用层反转顺序，恢复从旧到新的消息顺序。

## 7. agent_runs

`agent_runs` 表示一次用户输入触发的一次完整 agent loop。

```sql
CREATE TABLE IF NOT EXISTS agent_runs (
  run_pk INTEGER PRIMARY KEY AUTOINCREMENT,
  run_id TEXT NOT NULL,
  session_pk INTEGER NOT NULL,
  input_message_pk INTEGER,
  status TEXT NOT NULL DEFAULT 'running',
  stop_reason TEXT,
  step_count INTEGER NOT NULL DEFAULT 0,
  tool_call_count INTEGER NOT NULL DEFAULT 0,
  input_tokens INTEGER,
  output_tokens INTEGER,
  cached_input_tokens INTEGER,
  started_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  ended_at TEXT,
  error_json TEXT,
  result_json TEXT,

  FOREIGN KEY (session_pk) REFERENCES agent_sessions(session_pk) ON DELETE CASCADE,
  FOREIGN KEY (input_message_pk) REFERENCES session_messages(message_pk) ON DELETE SET NULL,
  CHECK (status IN ('running', 'completed', 'need_user_input', 'stopped', 'failed')),
  CHECK (error_json IS NULL OR json_valid(error_json)),
  CHECK (result_json IS NULL OR json_valid(result_json)),
  UNIQUE (session_pk, run_id)
);
```

当 run 进入 `need_user_input` 时，`agent_runs.result_json` 保存本次 Result，同时 `agent_sessions.pending_question_json` 保存可恢复的追问状态。这样后端重启后仍能判断下一条用户输入是否是追问回复。

字段说明：

| 字段 | 说明 |
| --- | --- |
| `run_id` | 一次 agent loop 的 ID |
| `input_message_pk` | 触发本次 run 的用户消息 |
| `status` | 本次 run 状态 |
| `stop_reason` | 停止原因 |
| `step_count` | 实际 step 数 |
| `tool_call_count` | 工具调用次数 |
| `cached_input_tokens` | 如果 LLM 返回前缀缓存 token，可记录 |
| `error_json` | 结构化错误 |
| `result_json` | 最终 AgentResult |

索引：

```sql
CREATE INDEX IF NOT EXISTS idx_agent_runs_session_recent
ON agent_runs (session_pk, run_pk DESC);

CREATE INDEX IF NOT EXISTS idx_agent_runs_status
ON agent_runs (status, started_at);
```

## 8. agent_steps

`agent_steps` 保存 agent loop 每一步的 judgement 和 action。

```sql
CREATE TABLE IF NOT EXISTS agent_steps (
  step_pk INTEGER PRIMARY KEY AUTOINCREMENT,
  step_id TEXT NOT NULL,
  session_pk INTEGER NOT NULL,
  run_pk INTEGER NOT NULL,
  step_index INTEGER NOT NULL,
  judgement_json TEXT NOT NULL,
  action_type TEXT NOT NULL,
  action_status TEXT NOT NULL DEFAULT 'created',
  model TEXT,
  input_tokens INTEGER,
  output_tokens INTEGER,
  cached_input_tokens INTEGER,
  started_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  ended_at TEXT,
  error_json TEXT,

  FOREIGN KEY (session_pk) REFERENCES agent_sessions(session_pk) ON DELETE CASCADE,
  FOREIGN KEY (run_pk) REFERENCES agent_runs(run_pk) ON DELETE CASCADE,
  CHECK (json_valid(judgement_json)),
  CHECK (action_type IN ('final', 'tool_call', 'ask_user', 'stop')),
  CHECK (action_status IN ('created', 'validated', 'executed', 'rejected', 'failed')),
  CHECK (error_json IS NULL OR json_valid(error_json)),
  UNIQUE (run_pk, step_index),
  UNIQUE (session_pk, step_id)
);
```

字段说明：

| 字段 | 说明 |
| --- | --- |
| `step_index` | 当前 run 内第几步，从 1 开始 |
| `judgement_json` | LLM 输出解析后的结构化 judgement |
| `action_type` | 本步动作类型 |
| `action_status` | 动作状态 |
| `model` | 使用的模型 |
| `cached_input_tokens` | LLM 前缀缓存命中 token |
| `error_json` | 本 step 的解析或校验错误 |

索引：

```sql
CREATE INDEX IF NOT EXISTS idx_agent_steps_run
ON agent_steps (run_pk, step_index);

CREATE INDEX IF NOT EXISTS idx_agent_steps_session
ON agent_steps (session_pk, step_pk DESC);
```

## 9. tool_calls

`tool_calls` 保存工具调用参数和 observation。

```sql
CREATE TABLE IF NOT EXISTS tool_calls (
  tool_call_pk INTEGER PRIMARY KEY AUTOINCREMENT,
  tool_call_id TEXT NOT NULL,
  session_pk INTEGER NOT NULL,
  run_pk INTEGER NOT NULL,
  step_pk INTEGER NOT NULL,
  tool_name TEXT NOT NULL,
  arguments_json TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'created',
  result_summary TEXT,
  result_json TEXT,
  error_json TEXT,
  started_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  ended_at TEXT,
  duration_ms INTEGER,

  FOREIGN KEY (session_pk) REFERENCES agent_sessions(session_pk) ON DELETE CASCADE,
  FOREIGN KEY (run_pk) REFERENCES agent_runs(run_pk) ON DELETE CASCADE,
  FOREIGN KEY (step_pk) REFERENCES agent_steps(step_pk) ON DELETE CASCADE,
  CHECK (json_valid(arguments_json)),
  CHECK (result_json IS NULL OR json_valid(result_json)),
  CHECK (error_json IS NULL OR json_valid(error_json)),
  CHECK (status IN ('created', 'running', 'success', 'failed', 'timeout', 'rejected')),
  UNIQUE (session_pk, tool_call_id)
);
```

字段说明：

| 字段 | 说明 |
| --- | --- |
| `tool_name` | 工具名，例如 `calculator`、`search`、`todo` |
| `arguments_json` | 工具调用参数 |
| `status` | 工具执行状态 |
| `result_summary` | 进入 LLM context 的结果摘要 |
| `result_json` | 完整结构化结果 |
| `error_json` | 错误码、错误信息、是否可恢复 |
| `duration_ms` | 工具耗时 |

索引：

```sql
CREATE INDEX IF NOT EXISTS idx_tool_calls_run
ON tool_calls (run_pk, tool_call_pk);

CREATE INDEX IF NOT EXISTS idx_tool_calls_session_recent
ON tool_calls (session_pk, tool_call_pk DESC);

CREATE INDEX IF NOT EXISTS idx_tool_calls_tool_status
ON tool_calls (tool_name, status, started_at);
```

注意：

- `arguments_json` 可能包含用户输入，trace 展示时要按配置脱敏。
- LLM context 默认只使用 `result_summary` 和必要 `result_json` 字段。
- 不要把完整工具原始输出无条件塞进 `session_messages`。

## 10. session_facts

`session_facts` 保存当前 session 内已确认事实、偏好和约束。

```sql
CREATE TABLE IF NOT EXISTS session_facts (
  fact_pk INTEGER PRIMARY KEY AUTOINCREMENT,
  fact_id TEXT NOT NULL,
  session_pk INTEGER NOT NULL,
  kind TEXT NOT NULL DEFAULT 'fact',
  content TEXT NOT NULL,
  source TEXT,
  source_ref TEXT,
  confidence REAL NOT NULL DEFAULT 1.0,
  status TEXT NOT NULL DEFAULT 'active',
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (session_pk) REFERENCES agent_sessions(session_pk) ON DELETE CASCADE,
  CHECK (kind IN ('fact', 'preference', 'constraint', 'assumption')),
  CHECK (status IN ('active', 'superseded', 'deleted')),
  CHECK (confidence >= 0.0 AND confidence <= 1.0),
  UNIQUE (session_pk, fact_id)
);
```

示例：

```text
fact: 城市是上海
preference: 用户希望结果尽量简洁
constraint: 不要影响其他 session 的待办
assumption: 今天按 Asia/Shanghai 计算
```

索引：

```sql
CREATE INDEX IF NOT EXISTS idx_session_facts_active
ON session_facts (session_pk, kind, status);
```

## 11. session_pending_items

`session_pending_items` 保存当前 session 内尚未完成的任务项。

```sql
CREATE TABLE IF NOT EXISTS session_pending_items (
  item_pk INTEGER PRIMARY KEY AUTOINCREMENT,
  item_id TEXT NOT NULL,
  session_pk INTEGER NOT NULL,
  run_pk INTEGER,
  title TEXT NOT NULL,
  description TEXT,
  status TEXT NOT NULL DEFAULT 'pending',
  priority INTEGER NOT NULL DEFAULT 0,
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  completed_at TEXT,

  FOREIGN KEY (session_pk) REFERENCES agent_sessions(session_pk) ON DELETE CASCADE,
  FOREIGN KEY (run_pk) REFERENCES agent_runs(run_pk) ON DELETE SET NULL,
  CHECK (status IN ('pending', 'in_progress', 'completed', 'failed', 'cancelled')),
  UNIQUE (session_pk, item_id)
);
```

用途：

- 判断任务是否已完成。
- 支持多步骤任务，例如“查天气，然后记待办”。
- 防止 final answer 声称完成未完成事项。

索引：

```sql
CREATE INDEX IF NOT EXISTS idx_session_pending_items_status
ON session_pending_items (session_pk, status, priority DESC, item_pk);
```

## 12. context_snapshots

`context_snapshots` 是可选表，用于调试某次 LLM 调用实际看到的上下文摘要。

不建议默认保存完整 prompt，可能包含用户隐私和大量 token。MVP 可以只保存摘要、hash 和 token 统计。

```sql
CREATE TABLE IF NOT EXISTS context_snapshots (
  snapshot_pk INTEGER PRIMARY KEY AUTOINCREMENT,
  snapshot_id TEXT NOT NULL,
  session_pk INTEGER NOT NULL,
  run_pk INTEGER NOT NULL,
  step_pk INTEGER,
  static_prefix_hash TEXT,
  session_prefix_hash TEXT,
  context_summary TEXT,
  context_json TEXT,
  input_tokens INTEGER,
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (session_pk) REFERENCES agent_sessions(session_pk) ON DELETE CASCADE,
  FOREIGN KEY (run_pk) REFERENCES agent_runs(run_pk) ON DELETE CASCADE,
  FOREIGN KEY (step_pk) REFERENCES agent_steps(step_pk) ON DELETE SET NULL,
  CHECK (context_json IS NULL OR json_valid(context_json)),
  UNIQUE (session_pk, snapshot_id)
);
```

索引：

```sql
CREATE INDEX IF NOT EXISTS idx_context_snapshots_run
ON context_snapshots (run_pk, snapshot_pk);
```

## 13. schema_migrations

用于记录 SQLite schema 版本。

```sql
CREATE TABLE IF NOT EXISTS schema_migrations (
  version INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  applied_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

示例：

```sql
INSERT INTO schema_migrations (version, name)
VALUES (1, 'init_agent_session_schema');
```

### 13.1 Migration v2: pending question

如果已有 v1 数据库，需要增加追问持久化字段：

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

SQLite 不能通过简单 `ALTER TABLE` 给已有表追加 `CHECK (json_valid(...))`。迁移库由应用层校验 `pending_question_json`，新建库 DDL 直接包含 CHECK。

## 14. 创建会话流程

创建或恢复 session：

```sql
INSERT INTO agent_sessions (session_id, user_id, title, metadata_json)
VALUES (?, ?, ?, ?)
ON CONFLICT(user_id, session_id) DO UPDATE SET
  last_active_at = CURRENT_TIMESTAMP,
  updated_at = CURRENT_TIMESTAMP
RETURNING session_pk;
```

注意：

- 如果 `deleted_at` 不为空，不建议直接复活，应该创建新 session 或显式恢复。
- SQLite 的 `RETURNING` 需要较新版本支持；不支持时可以插入后再 select。

## 15. 用户输入写入流程

一次用户输入进入系统时：

```text
1. 用 user_id + session_id 获取 session_pk
2. 开启事务
3. 写入 user message
4. 创建 agent_run
5. 提交事务
6. 开始 agent loop
```

示例：

```sql
BEGIN;

INSERT INTO session_messages (
  message_id,
  session_pk,
  run_id,
  turn_index,
  role,
  content,
  visibility
) VALUES (?, ?, ?, ?, 'user', ?, 'context');

INSERT INTO agent_runs (
  run_id,
  session_pk,
  input_message_pk,
  status
) VALUES (?, ?, last_insert_rowid(), 'running');

COMMIT;
```

## 16. Agent Step 写入流程

每一步 loop：

```text
1. LLM 输出 judgement
2. Runtime 解析和校验
3. 写入 agent_steps
4. 如果是 tool_call，写入 tool_calls
5. 工具完成后更新 tool_calls
6. 根据 observation 更新 messages/facts/pending items
```

示例：

```sql
INSERT INTO agent_steps (
  step_id,
  session_pk,
  run_pk,
  step_index,
  judgement_json,
  action_type,
  action_status,
  model,
  input_tokens,
  output_tokens,
  cached_input_tokens
) VALUES (?, ?, ?, ?, ?, ?, 'validated', ?, ?, ?, ?);
```

工具调用：

```sql
INSERT INTO tool_calls (
  tool_call_id,
  session_pk,
  run_pk,
  step_pk,
  tool_name,
  arguments_json,
  status
) VALUES (?, ?, ?, ?, ?, ?, 'running');
```

工具完成：

```sql
UPDATE tool_calls
SET
  status = ?,
  result_summary = ?,
  result_json = ?,
  error_json = ?,
  ended_at = CURRENT_TIMESTAMP,
  duration_ms = ?
WHERE tool_call_pk = ?
  AND session_pk = ?;
```

这里 `AND session_pk = ?` 是额外隔离保护。

## 17. Final Result 写入流程

Agent loop 结束后：

```sql
UPDATE agent_runs
SET
  status = ?,
  stop_reason = ?,
  step_count = ?,
  tool_call_count = ?,
  input_tokens = ?,
  output_tokens = ?,
  cached_input_tokens = ?,
  ended_at = CURRENT_TIMESTAMP,
  result_json = ?,
  error_json = ?
WHERE run_pk = ?
  AND session_pk = ?;
```

如果有 assistant final answer：

```sql
INSERT INTO session_messages (
  message_id,
  session_pk,
  run_id,
  turn_index,
  role,
  content,
  visibility
) VALUES (?, ?, ?, ?, 'assistant', ?, 'context');
```

如果是 trace-only 的内部信息：

```sql
INSERT INTO session_messages (
  message_id,
  session_pk,
  run_id,
  turn_index,
  role,
  content,
  visibility
) VALUES (?, ?, ?, ?, 'system', ?, 'trace_only');
```

如果结果是 `need_user_input`，还必须写入 session 级 pending question：

```sql
UPDATE agent_sessions
SET
  pending_question_json = ?,
  pending_run_id = ?,
  updated_at = CURRENT_TIMESTAMP,
  last_active_at = CURRENT_TIMESTAMP
WHERE session_pk = ?;
```

推荐 `pending_question_json`：

```json
{
  "question": "你要把待办记到哪一天？",
  "missingInformation": ["todo_date"],
  "sourceRunId": "run_001",
  "sourceStep": 2,
  "createdAt": "2026-07-05T22:10:00+08:00"
}
```

当用户下一轮回复该问题并成功合并到原任务时，必须清空：

```sql
UPDATE agent_sessions
SET
  pending_question_json = NULL,
  pending_run_id = NULL,
  updated_at = CURRENT_TIMESTAMP,
  last_active_at = CURRENT_TIMESTAMP
WHERE session_pk = ?;
```

## 18. Context 恢复查询

构建 LLM context 时，建议读取：

### 18.1 Session 摘要

```sql
SELECT summary
     , pending_question_json
FROM agent_sessions
WHERE session_pk = ?
  AND deleted_at IS NULL;
```

如果 `pending_question_json` 不为空，Input 模块应把当前用户输入标记为 `clarification_reply`，合并到原 goal，而不是创建全新任务。

### 18.2 最近消息

```sql
SELECT role, name, content, content_json, created_at
FROM session_messages
WHERE session_pk = ?
  AND visibility = 'context'
ORDER BY message_pk DESC
LIMIT ?;
```

### 18.3 已知事实

```sql
SELECT kind, content, confidence
FROM session_facts
WHERE session_pk = ?
  AND status = 'active'
ORDER BY fact_pk ASC;
```

### 18.4 未完成事项

```sql
SELECT item_id, title, description, status, priority
FROM session_pending_items
WHERE session_pk = ?
  AND status IN ('pending', 'in_progress')
ORDER BY priority DESC, item_pk ASC;
```

### 18.5 最近工具 observation

```sql
SELECT tool_name, status, result_summary, result_json, error_json
FROM tool_calls
WHERE session_pk = ?
ORDER BY tool_call_pk DESC
LIMIT ?;
```

## 19. 会话隔离设计

### 19.1 强制 session_pk 归属

所有子表必须包含 `session_pk`，并且外键引用 `agent_sessions`。

```text
不要只靠 run_id、message_id、tool_call_id 查询。
这些 ID 可能全局唯一，但查询时仍应带 session_pk。
```

推荐查询模式：

```sql
SELECT *
FROM session_messages
WHERE session_pk = ?
ORDER BY message_pk DESC
LIMIT ?;
```

不推荐：

```sql
SELECT *
FROM session_messages
WHERE run_id = ?;
```

### 19.2 user_id 来自认证层

`user_id` 应来自服务端认证结果，不应信任客户端传入。

推荐接口：

```ts
type RequestContext = {
  authUserId: string;
  sessionId: string;
};
```

服务端用：

```ts
resolveSession(authUserId, sessionId);
```

不要让客户端同时传 `userId` 和 `sessionId` 决定访问范围。

### 19.3 session_id 只在 user_id 内唯一

数据库约束：

```sql
UNIQUE (user_id, session_id)
```

这样不同用户可以都有 `session_id = window_1`，但不会冲突。

### 19.4 写入时带 session_pk 条件

更新和删除都应带 `session_pk`。

推荐：

```sql
UPDATE tool_calls
SET status = 'success'
WHERE tool_call_pk = ?
  AND session_pk = ?;
```

不推荐：

```sql
UPDATE tool_calls
SET status = 'success'
WHERE tool_call_pk = ?;
```

### 19.5 不跨 session 聚合 context

ContextBuilder 只能读取当前 `session_pk` 下的数据。

禁止：

- 读取同一 `user_id` 的所有消息作为上下文。
- 把窗口 1 的 summary 合并到窗口 2。
- 把用户级 todo 历史无过滤塞进当前 session。

如果未来需要用户级长期记忆，应设计独立的 `user_memories`，并通过权限和检索策略选择性注入。

## 20. 事务边界

建议事务边界：

### 20.1 用户输入入库

```text
session upsert + user message + agent_run 创建
```

放在一个事务里。

### 20.2 单个工具调用

```text
agent_step + tool_call created
```

可以一个事务。

工具执行完成后：

```text
tool_call update + observation message + pending item update
```

再一个事务。

### 20.3 run 结束

```text
agent_run update + assistant message + session summary update
```

放在一个事务里。

不要在长时间工具执行期间持有 SQLite 写事务。

## 21. 并发与锁

SQLite 是单写多读模型。建议：

- 一个 agent run 内串行执行 step。
- 同一个 session 同一时间只允许一个 active run。
- 不同 session 可以排队写入，但不要长期占用事务。
- 启用 WAL。
- 写操作短事务化。

防止同一 session 并发 run：

```sql
CREATE UNIQUE INDEX IF NOT EXISTS idx_agent_runs_one_running_per_session
ON agent_runs (session_pk)
WHERE status = 'running';
```

如果用户连续发送消息，策略可以是：

- 排队处理。
- 拒绝并提示当前 session 正在运行。
- 取消旧 run 后启动新 run。

MVP 推荐：同一 session 只允许一个 running run。

## 22. 数据清理策略

建议清理：

- 过期 session。
- trace-only 消息。
- 过长 tool result。
- 旧 context snapshot。

软删除 session：

```sql
UPDATE agent_sessions
SET status = 'deleted',
    deleted_at = CURRENT_TIMESTAMP,
    updated_at = CURRENT_TIMESTAMP
WHERE session_pk = ?
  AND user_id = ?;
```

清理过期 session：

```sql
UPDATE agent_sessions
SET status = 'expired',
    deleted_at = CURRENT_TIMESTAMP,
    updated_at = CURRENT_TIMESTAMP
WHERE expires_at IS NOT NULL
  AND expires_at < CURRENT_TIMESTAMP
  AND deleted_at IS NULL;
```

如果需要释放空间：

```sql
VACUUM;
```

不要频繁 `VACUUM`，它会锁库。

## 23. JSON 字段设计

SQLite 可以用 `TEXT + json_valid()` 存 JSON。

适合 JSON 的字段：

- `metadata_json`
- `content_json`
- `judgement_json`
- `arguments_json`
- `result_json`
- `error_json`
- `result_json`

原则：

- 经常用于 WHERE 的字段不要只放 JSON。
- 状态、时间、tool_name、session_pk 要独立列。
- 大字段可以放 JSON，但 context 读取时优先使用 summary。

例如 `tool_calls.status` 应该是独立列，而不是只放在 `result_json` 里。

## 24. 最小 DDL 汇总

如果只做 MVP，可以先创建这些表：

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

CREATE TABLE IF NOT EXISTS session_messages (
  message_pk INTEGER PRIMARY KEY AUTOINCREMENT,
  message_id TEXT NOT NULL,
  session_pk INTEGER NOT NULL,
  run_id TEXT,
  turn_index INTEGER NOT NULL,
  role TEXT NOT NULL,
  name TEXT,
  content TEXT NOT NULL,
  content_json TEXT,
  visibility TEXT NOT NULL DEFAULT 'context',
  token_count INTEGER,
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (session_pk) REFERENCES agent_sessions(session_pk) ON DELETE CASCADE,
  CHECK (role IN ('user', 'assistant', 'tool', 'system')),
  CHECK (visibility IN ('context', 'trace_only', 'hidden')),
  CHECK (content_json IS NULL OR json_valid(content_json)),
  UNIQUE (session_pk, message_id)
);

CREATE TABLE IF NOT EXISTS agent_runs (
  run_pk INTEGER PRIMARY KEY AUTOINCREMENT,
  run_id TEXT NOT NULL,
  session_pk INTEGER NOT NULL,
  input_message_pk INTEGER,
  status TEXT NOT NULL DEFAULT 'running',
  stop_reason TEXT,
  step_count INTEGER NOT NULL DEFAULT 0,
  tool_call_count INTEGER NOT NULL DEFAULT 0,
  input_tokens INTEGER,
  output_tokens INTEGER,
  cached_input_tokens INTEGER,
  started_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  ended_at TEXT,
  error_json TEXT,
  result_json TEXT,
  FOREIGN KEY (session_pk) REFERENCES agent_sessions(session_pk) ON DELETE CASCADE,
  FOREIGN KEY (input_message_pk) REFERENCES session_messages(message_pk) ON DELETE SET NULL,
  CHECK (status IN ('running', 'completed', 'need_user_input', 'stopped', 'failed')),
  CHECK (error_json IS NULL OR json_valid(error_json)),
  CHECK (result_json IS NULL OR json_valid(result_json)),
  UNIQUE (session_pk, run_id)
);

CREATE TABLE IF NOT EXISTS agent_steps (
  step_pk INTEGER PRIMARY KEY AUTOINCREMENT,
  step_id TEXT NOT NULL,
  session_pk INTEGER NOT NULL,
  run_pk INTEGER NOT NULL,
  step_index INTEGER NOT NULL,
  judgement_json TEXT NOT NULL,
  action_type TEXT NOT NULL,
  action_status TEXT NOT NULL DEFAULT 'created',
  model TEXT,
  input_tokens INTEGER,
  output_tokens INTEGER,
  cached_input_tokens INTEGER,
  started_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  ended_at TEXT,
  error_json TEXT,
  FOREIGN KEY (session_pk) REFERENCES agent_sessions(session_pk) ON DELETE CASCADE,
  FOREIGN KEY (run_pk) REFERENCES agent_runs(run_pk) ON DELETE CASCADE,
  CHECK (json_valid(judgement_json)),
  CHECK (action_type IN ('final', 'tool_call', 'ask_user', 'stop')),
  CHECK (action_status IN ('created', 'validated', 'executed', 'rejected', 'failed')),
  CHECK (error_json IS NULL OR json_valid(error_json)),
  UNIQUE (run_pk, step_index),
  UNIQUE (session_pk, step_id)
);

CREATE TABLE IF NOT EXISTS tool_calls (
  tool_call_pk INTEGER PRIMARY KEY AUTOINCREMENT,
  tool_call_id TEXT NOT NULL,
  session_pk INTEGER NOT NULL,
  run_pk INTEGER NOT NULL,
  step_pk INTEGER NOT NULL,
  tool_name TEXT NOT NULL,
  arguments_json TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'created',
  result_summary TEXT,
  result_json TEXT,
  error_json TEXT,
  started_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  ended_at TEXT,
  duration_ms INTEGER,
  FOREIGN KEY (session_pk) REFERENCES agent_sessions(session_pk) ON DELETE CASCADE,
  FOREIGN KEY (run_pk) REFERENCES agent_runs(run_pk) ON DELETE CASCADE,
  FOREIGN KEY (step_pk) REFERENCES agent_steps(step_pk) ON DELETE CASCADE,
  CHECK (json_valid(arguments_json)),
  CHECK (result_json IS NULL OR json_valid(result_json)),
  CHECK (error_json IS NULL OR json_valid(error_json)),
  CHECK (status IN ('created', 'running', 'success', 'failed', 'timeout', 'rejected')),
  UNIQUE (session_pk, tool_call_id)
);
```

最小索引：

```sql
CREATE INDEX IF NOT EXISTS idx_agent_sessions_user_active
ON agent_sessions (user_id, last_active_at DESC)
WHERE deleted_at IS NULL;

CREATE INDEX IF NOT EXISTS idx_agent_sessions_pending_question
ON agent_sessions (user_id, pending_run_id)
WHERE pending_question_json IS NOT NULL AND deleted_at IS NULL;

CREATE INDEX IF NOT EXISTS idx_session_messages_recent
ON session_messages (session_pk, message_pk DESC);

CREATE INDEX IF NOT EXISTS idx_agent_runs_session_recent
ON agent_runs (session_pk, run_pk DESC);

CREATE INDEX IF NOT EXISTS idx_agent_steps_run
ON agent_steps (run_pk, step_index);

CREATE INDEX IF NOT EXISTS idx_tool_calls_run
ON tool_calls (run_pk, tool_call_pk);

CREATE UNIQUE INDEX IF NOT EXISTS idx_agent_runs_one_running_per_session
ON agent_runs (session_pk)
WHERE status = 'running';
```

## 25. Repository 接口建议

建议封装 `SessionRepository`，不要让业务层到处写 SQL。

```ts
type SessionRepository = {
  resolveSession(input: {
    userId: string;
    sessionId: string;
    metadata?: Record<string, unknown>;
  }): Promise<{ sessionPk: number }>;

  appendMessage(input: {
    sessionPk: number;
    runId?: string;
    turnIndex: number;
    role: "user" | "assistant" | "tool" | "system";
    content: string;
    contentJson?: unknown;
    visibility?: "context" | "trace_only" | "hidden";
  }): Promise<{ messagePk: number }>;

  createRun(input: {
    sessionPk: number;
    runId: string;
    inputMessagePk: number;
  }): Promise<{ runPk: number }>;

  loadContext(input: {
    userId: string;
    sessionId: string;
    recentMessageLimit: number;
  }): Promise<SessionContext>;
};
```

隔离原则应该写在 repository 里：

- 外部传 `userId + sessionId`。
- repository 解析成 `sessionPk`。
- 业务层后续只拿 `sessionPk` 操作。
- 所有 update/delete 附带 `sessionPk` 条件。

## 26. 测试场景

至少覆盖：

| 场景 | 期望 |
| --- | --- |
| 同一用户两个 session | 消息互不影响 |
| 不同用户相同 session_id | 各自创建独立 session |
| 读取窗口 1 context | 不包含窗口 2 消息 |
| 工具调用完成 | `tool_calls` 写入 result_summary |
| run completed | `agent_runs` 更新 status 和 result_json |
| 同一 session 并发创建 running run | 第二个被唯一索引拒绝 |
| 删除 session | 子表通过 cascade 删除或软删除后不可读 |
| context 恢复 | 加载 summary、recent messages、facts、pending items |
| 工具失败 | error_json 写入且可用于下一轮 context |

测试示例：

```text
user_a/window_1:
  user: 查天气记待办

user_a/window_2:
  user: 写周报记待办

loadContext(user_a, window_1)
  -> 只能看到“查天气记待办”

loadContext(user_a, window_2)
  -> 只能看到“写周报记待办”
```

## 27. 总结

SQLite 持久化会话的核心设计是：

- `agent_sessions` 用 `user_id + session_id` 唯一定位一个窗口会话。
- 所有子表都带 `session_pk`，通过外键归属到唯一 session。
- ContextBuilder 只读取当前 `session_pk` 下的数据。
- trace 和 context 分开存，避免把完整日志塞回 LLM。
- 同一 session 同时只允许一个 running run，降低并发复杂度。
- 更新和删除都带 `session_pk` 条件，避免跨会话误操作。

这样可以满足当前 Agent 的多窗口会话隔离、多轮追问、工具 trace 和基础 context 恢复需求。
