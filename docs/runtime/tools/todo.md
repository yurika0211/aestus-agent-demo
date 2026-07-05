# Todo Tool 设计说明

Todo tool 用于让 Agent 管理当前会话下的待办列表。它的核心能力是创建、查询、更新、完成和删除 todo item，使 Agent 能完成“查到信息后帮我记下来”“把这件事加入待办”“列出我还没做的事情”这类任务。

一句话概括：

```text
todo 是一个有副作用的状态管理工具，必须绑定 user_id + session_id 做会话隔离。
```

## 1. Tool 名称

推荐名称：

```text
todo
```

命名原则：

- 使用小写英文。
- 名称短，但语义明确。
- 不暴露存储实现，例如 `sqlite_todo`。
- 不把具体动作写进名称，例如 `create_todo`。

不推荐：

```text
todo_list_manager
task_db
sqlite_todo
create_todo_item
```

原因：

- `todo_list_manager` 偏长，不适合作为高频工具名。
- `task_db` 暴露实现和存储概念。
- `sqlite_todo` 把工具和存储强绑定。
- `create_todo_item` 只能表达创建，无法覆盖查询、更新、完成等 todolist 功能。

## 2. Tool 描述

推荐英文描述：

```text
Manage the todo list for the current user session. Use this tool to create, list,
get, update, complete, or delete todo items. Todo items are scoped to the current
session unless the runtime explicitly provides another scope. Do not use this tool
for reminders, calendar scheduling, sending notifications, or modifying todos from
other sessions.
```

中文描述：

```text
管理当前用户会话下的待办列表。
适用于创建、查询、更新、完成或删除 todo item。
默认只操作当前 session 的 todo，不要跨 session 修改待办。
不要把它当成日历、提醒通知或后台任务调度工具。
```

描述要让 LLM 明确：

- 这个工具能管理 todolist。
- 这是有副作用的工具。
- 默认作用域是当前 session。
- 它不是提醒系统，也不是日历系统。

## 3. 功能范围

推荐支持这些 action：

| action | 说明 |
| --- | --- |
| `create` | 创建 todo item |
| `list` | 查询 todo 列表 |
| `get` | 查看单个 todo item |
| `update` | 更新 todo item |
| `complete` | 标记 todo item 为完成 |
| `delete` | 删除 todo item |
| `clear_completed` | 清理已完成 todo |

MVP 阶段至少支持：

- `create`
- `list`
- `complete`

建议支持：

- `update`
- `delete`

可选支持：

- `get`
- `clear_completed`
- `tag`
- `priority`
- `due_at`

## 4. 作用域设计

Todo tool 必须有明确作用域。

当前需求里，同一用户不同窗口应该互相隔离：

```text
用户 A / 窗口 1：查天气记待办
用户 A / 窗口 2：写周报记待办
```

因此默认作用域应该是：

```text
scope = session
session_key = user_id + session_id
```

也就是说：

- 窗口 1 创建的 todo 不会出现在窗口 2。
- 窗口 2 的 todo 不会影响窗口 1。
- LLM 不能通过参数指定其他用户或其他 session。

Runtime 执行工具时应注入：

```ts
type ToolRuntimeContext = {
  userId: string;
  sessionId: string;
  sessionPk: number;
  runId: string;
};
```

LLM 不应该传：

- `user_id`
- `session_id`
- `session_pk`
- `owner_id`

这些字段由 Runtime 注入，避免模型误操作其他会话。

## 5. 参数 Schema 设计

Todo tool 可以设计成一个工具加 `action` 参数。

推荐顶层结构：

```json
{
  "action": "create | list | get | update | complete | delete | clear_completed",
  "todo_id": "optional todo id",
  "title": "optional title",
  "description": "optional description",
  "status": "optional status filter or update value",
  "priority": "optional priority",
  "due_at": "optional due datetime",
  "tags": "optional tags",
  "limit": "optional list limit"
}
```

这种设计的好处：

- 只有一个 `todo` tool，LLM 容易选择。
- todolist 能力集中管理。
- Runtime 可以按 `action` 做权限和参数校验。
- 后续扩展 action 不需要新增工具名。

缺点：

- 不同 action 的必填参数不同。
- schema 会比单一动作工具复杂。

## 6. 推荐 JSON Schema

如果工具调用系统支持 `oneOf`，推荐使用条件 schema：

```json
{
  "type": "object",
  "oneOf": [
    {
      "type": "object",
      "properties": {
        "action": {
          "const": "create",
          "description": "Create a new todo item."
        },
        "title": {
          "type": "string",
          "description": "Short todo title."
        },
        "description": {
          "type": "string",
          "description": "Optional todo details."
        },
        "due_at": {
          "type": "string",
          "description": "Optional due date or datetime in ISO 8601 format."
        },
        "priority": {
          "type": "string",
          "enum": ["low", "medium", "high"],
          "description": "Optional priority."
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "Optional tags."
        }
      },
      "required": ["action", "title"],
      "additionalProperties": false
    },
    {
      "type": "object",
      "properties": {
        "action": {
          "const": "list",
          "description": "List todo items."
        },
        "status": {
          "type": "string",
          "enum": ["pending", "in_progress", "completed", "cancelled", "all"],
          "description": "Status filter."
        },
        "limit": {
          "type": "integer",
          "minimum": 1,
          "maximum": 100,
          "description": "Maximum number of todo items to return."
        }
      },
      "required": ["action"],
      "additionalProperties": false
    },
    {
      "type": "object",
      "properties": {
        "action": {
          "const": "get",
          "description": "Get one todo item by id."
        },
        "todo_id": {
          "type": "string",
          "description": "Todo item id."
        }
      },
      "required": ["action", "todo_id"],
      "additionalProperties": false
    },
    {
      "type": "object",
      "properties": {
        "action": {
          "const": "update",
          "description": "Update a todo item."
        },
        "todo_id": {
          "type": "string",
          "description": "Todo item id."
        },
        "title": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "due_at": {
          "type": "string",
          "description": "Optional due date or datetime in ISO 8601 format."
        },
        "priority": {
          "type": "string",
          "enum": ["low", "medium", "high"]
        },
        "status": {
          "type": "string",
          "enum": ["pending", "in_progress", "completed", "cancelled"]
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      },
      "required": ["action", "todo_id"],
      "additionalProperties": false
    },
    {
      "type": "object",
      "properties": {
        "action": {
          "const": "complete",
          "description": "Mark a todo item as completed."
        },
        "todo_id": {
          "type": "string",
          "description": "Todo item id."
        }
      },
      "required": ["action", "todo_id"],
      "additionalProperties": false
    },
    {
      "type": "object",
      "properties": {
        "action": {
          "const": "delete",
          "description": "Delete a todo item."
        },
        "todo_id": {
          "type": "string",
          "description": "Todo item id."
        }
      },
      "required": ["action", "todo_id"],
      "additionalProperties": false
    },
    {
      "type": "object",
      "properties": {
        "action": {
          "const": "clear_completed",
          "description": "Delete completed todo items in the current session."
        }
      },
      "required": ["action"],
      "additionalProperties": false
    }
  ]
}
```

## 7. MVP 简化 Schema

如果工具调用框架对 `oneOf` 支持不好，可以先使用扁平 schema，并在 Runtime 里按 action 做二次校验。

```json
{
  "type": "object",
  "properties": {
    "action": {
      "type": "string",
      "enum": ["create", "list", "get", "update", "complete", "delete", "clear_completed"],
      "description": "Todo action to execute."
    },
    "todo_id": {
      "type": "string",
      "description": "Todo item id. Required for get, update, complete, and delete."
    },
    "title": {
      "type": "string",
      "description": "Todo title. Required for create. Optional for update."
    },
    "description": {
      "type": "string",
      "description": "Optional todo details."
    },
    "due_at": {
      "type": "string",
      "description": "Optional due date or datetime in ISO 8601 format."
    },
    "priority": {
      "type": "string",
      "enum": ["low", "medium", "high"],
      "description": "Optional priority."
    },
    "status": {
      "type": "string",
      "enum": ["pending", "in_progress", "completed", "cancelled", "all"],
      "description": "Status value or list filter."
    },
    "tags": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "description": "Optional tags."
    },
    "limit": {
      "type": "integer",
      "minimum": 1,
      "maximum": 100,
      "description": "Maximum number of todo items to return for list."
    }
  },
  "required": ["action"],
  "additionalProperties": false
}
```

Runtime 校验规则：

| action | 必填参数 |
| --- | --- |
| `create` | `title` |
| `list` | 无 |
| `get` | `todo_id` |
| `update` | `todo_id`，且至少一个可更新字段 |
| `complete` | `todo_id` |
| `delete` | `todo_id` |
| `clear_completed` | 无 |

MVP 推荐先使用扁平 schema，减少集成成本。

## 8. 参数约束

建议参数限制：

| 参数 | 限制 |
| --- | --- |
| `title` | 1-120 字符 |
| `description` | 最多 2000 字符 |
| `due_at` | ISO 8601 日期或日期时间 |
| `priority` | `low`、`medium`、`high` |
| `status` | `pending`、`in_progress`、`completed`、`cancelled` |
| `tags` | 最多 10 个，每个 1-32 字符 |
| `limit` | 1-100，默认 20 |

需要拒绝：

- 空 title。
- 超长 title。
- 无效日期。
- 不支持的 status。
- 更新时没有任何可更新字段。
- 操作不属于当前 session 的 todo。

## 9. 返回结构

统一返回结构：

```ts
type TodoToolResult =
  | TodoSuccessResult
  | TodoFailedResult;

type TodoSuccessResult = {
  status: "success";
  action: TodoAction;
  summary: string;
  todo?: TodoItem;
  todos?: TodoItem[];
  count?: number;
};

type TodoFailedResult = {
  status: "failed";
  action: TodoAction;
  error: {
    code: TodoErrorCode;
    message: string;
    recoverable: boolean;
  };
};
```

Todo item 结构：

```ts
type TodoItem = {
  todo_id: string;
  title: string;
  description?: string;
  status: "pending" | "in_progress" | "completed" | "cancelled";
  priority: "low" | "medium" | "high";
  due_at?: string;
  tags: string[];
  created_at: string;
  updated_at: string;
  completed_at?: string;
};
```

成功示例：

```json
{
  "status": "success",
  "action": "create",
  "summary": "Todo created: 查看上海天气",
  "todo": {
    "todo_id": "todo_001",
    "title": "查看上海天气",
    "status": "pending",
    "priority": "medium",
    "tags": [],
    "created_at": "2026-07-05T21:50:00+08:00",
    "updated_at": "2026-07-05T21:50:00+08:00"
  }
}
```

失败示例：

```json
{
  "status": "failed",
  "action": "complete",
  "error": {
    "code": "todo_not_found",
    "message": "Todo item was not found in the current session.",
    "recoverable": true
  }
}
```

## 10. 错误码

推荐错误码：

| 错误码 | 含义 | 是否可恢复 |
| --- | --- | --- |
| `invalid_action` | 不支持的 action | 是 |
| `missing_title` | create 缺少 title | 是 |
| `missing_todo_id` | 需要 todo_id 但未提供 | 是 |
| `invalid_due_at` | 日期格式非法 | 是 |
| `invalid_status` | 状态值非法 | 是 |
| `invalid_priority` | 优先级非法 | 是 |
| `empty_update` | update 没有提供任何更新字段 | 是 |
| `todo_not_found` | 当前 session 中找不到 todo | 是 |
| `permission_denied` | 尝试访问不属于当前 session 的 todo | 否 |
| `storage_error` | 存储层错误 | 否 |
| `timeout` | 工具执行超时 | 可视情况 |
| `internal_error` | 工具内部错误 | 否 |

错误信息要短，能帮助 LLM 修正下一次调用。

## 11. Agent 调用策略

LLM 应该在这些场景调用 todo：

- 用户明确要求“记到待办”“加入 todo”“列一下待办”。
- 多步骤任务中，前一步工具返回结果后，需要把结果保存为待办。
- 用户要求标记某个事项完成。
- 用户要求查看当前会话中的待办。
- 用户要求修改或删除某个待办。

LLM 不应该在这些场景调用 todo：

- 只是解释概念。
- 用户没有要求保存或管理待办。
- 需要真实提醒、通知、日历事件。
- 缺少 todo 标题且无法从上下文合理推断。
- 要操作其他用户或其他 session 的 todo。

示例：查天气后记待办。

```json
{
  "action": "create",
  "title": "查看上海天气：多云，28℃",
  "description": "由 search 工具返回的天气结果创建。",
  "priority": "medium",
  "tags": ["weather"]
}
```

示例：列出未完成待办。

```json
{
  "action": "list",
  "status": "pending",
  "limit": 20
}
```

示例：完成待办。

```json
{
  "action": "complete",
  "todo_id": "todo_001"
}
```

## 12. 数据表设计

如果 todo 使用 SQLite 持久化，建议单独建表。

```sql
CREATE TABLE IF NOT EXISTS todo_items (
  todo_pk INTEGER PRIMARY KEY AUTOINCREMENT,
  todo_id TEXT NOT NULL,
  session_pk INTEGER NOT NULL,
  user_id TEXT NOT NULL,
  title TEXT NOT NULL,
  description TEXT,
  status TEXT NOT NULL DEFAULT 'pending',
  priority TEXT NOT NULL DEFAULT 'medium',
  due_at TEXT,
  tags_json TEXT,
  source_run_id TEXT,
  source_tool_call_id TEXT,
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  completed_at TEXT,
  deleted_at TEXT,

  FOREIGN KEY (session_pk) REFERENCES agent_sessions(session_pk) ON DELETE CASCADE,
  CHECK (status IN ('pending', 'in_progress', 'completed', 'cancelled')),
  CHECK (priority IN ('low', 'medium', 'high')),
  CHECK (tags_json IS NULL OR json_valid(tags_json)),
  UNIQUE (session_pk, todo_id)
);
```

索引：

```sql
CREATE INDEX IF NOT EXISTS idx_todo_items_session_status
ON todo_items (session_pk, status, todo_pk DESC)
WHERE deleted_at IS NULL;

CREATE INDEX IF NOT EXISTS idx_todo_items_session_due
ON todo_items (session_pk, due_at)
WHERE deleted_at IS NULL AND due_at IS NOT NULL;

CREATE INDEX IF NOT EXISTS idx_todo_items_user_recent
ON todo_items (user_id, todo_pk DESC)
WHERE deleted_at IS NULL;
```

字段说明：

| 字段 | 说明 |
| --- | --- |
| `todo_id` | 对外暴露的 todo ID |
| `session_pk` | 当前会话主键，用于隔离 |
| `user_id` | 冗余用户 ID，便于审计和用户级查询 |
| `title` | 待办标题 |
| `description` | 详情 |
| `status` | 待办状态 |
| `priority` | 优先级 |
| `due_at` | 截止时间 |
| `tags_json` | 标签数组 |
| `source_run_id` | 创建该 todo 的 agent run |
| `source_tool_call_id` | 创建该 todo 的工具调用 |
| `deleted_at` | 软删除 |

查询时必须带 `session_pk`：

```sql
SELECT *
FROM todo_items
WHERE session_pk = ?
  AND deleted_at IS NULL
  AND status = 'pending'
ORDER BY todo_pk DESC
LIMIT ?;
```

完成 todo：

```sql
UPDATE todo_items
SET
  status = 'completed',
  completed_at = CURRENT_TIMESTAMP,
  updated_at = CURRENT_TIMESTAMP
WHERE session_pk = ?
  AND todo_id = ?
  AND deleted_at IS NULL;
```

## 13. 会话隔离

Todo tool 的执行入口不接受 `session_pk`，而是由 Runtime 注入。

```ts
async function runTodoTool(
  input: TodoToolInput,
  runtime: ToolRuntimeContext
): Promise<TodoToolResult> {
  const sessionPk = runtime.sessionPk;
  // 所有数据库查询都必须带 sessionPk
}
```

隔离规则：

- `create`：写入当前 `session_pk`。
- `list`：只查询当前 `session_pk`。
- `get`：必须 `session_pk + todo_id` 匹配。
- `update`：必须 `session_pk + todo_id` 匹配。
- `complete`：必须 `session_pk + todo_id` 匹配。
- `delete`：必须 `session_pk + todo_id` 匹配。

禁止：

- 让 LLM 指定 `user_id`。
- 让 LLM 指定 `session_id`。
- 只用 `todo_id` 查询。
- 跨 session 列出所有 todo。

## 14. Runtime 校验

执行前校验：

```ts
function validateTodoInput(input: TodoToolInput): ValidationResult {
  if (!isSupportedAction(input.action)) {
    return reject("invalid_action");
  }

  if (input.action === "create" && !hasText(input.title)) {
    return reject("missing_title");
  }

  if (["get", "update", "complete", "delete"].includes(input.action) && !input.todo_id) {
    return reject("missing_todo_id");
  }

  if (input.action === "update" && !hasAnyUpdateField(input)) {
    return reject("empty_update");
  }

  if (input.due_at && !isIsoDateTime(input.due_at)) {
    return reject("invalid_due_at");
  }

  return allow();
}
```

执行后校验：

- 数据库影响行数为 0 时返回 `todo_not_found`。
- `list` 返回条数不能超过 `limit`。
- 返回给 LLM 的结果要用摘要，不要返回过长 JSON。

## 15. Result 与 Context 更新

Todo tool 成功后，需要更新两类上下文：

### 15.1 Tool observation

作为下一轮 judgement 的输入：

```json
{
  "tool": "todo",
  "status": "success",
  "summary": "Todo created: 查看上海天气",
  "data": {
    "todo_id": "todo_001",
    "title": "查看上海天气"
  }
}
```

### 15.2 Session pending items

系统使用 `session_pending_items` 判断 agent 任务是否还有未完成步骤，因此 todo 写入型 action 必须同步该表，不能作为可选行为。

- `create`：新增 pending item。
- `complete`：标记对应 pending item completed。
- `delete`：标记 cancelled 或删除。

这样 judgement 能判断任务是否已经完成。

同步规则：

| Todo action | `todo_items` | `session_pending_items` |
| --- | --- | --- |
| `create` | insert todo | insert 或 complete 对应“创建待办”步骤 |
| `complete` | status = completed | 对应 item status = completed |
| `delete` | deleted_at = now | 对应 item status = cancelled |
| `update` | update todo | 如影响任务条件，同步 description/status |
| `list` | read only | 不修改 |
| `get` | read only | 不修改 |

写入型 action 必须在同一事务内完成：

```text
BEGIN
  update/insert todo_items
  update session_pending_items
  insert tool_calls observation
COMMIT
```

如果任一步失败，整次 todo action 返回 failed observation，不能只写入其中一张表。

## 16. 最小实现接口

TypeScript 类型：

```ts
type TodoAction =
  | "create"
  | "list"
  | "get"
  | "update"
  | "complete"
  | "delete"
  | "clear_completed";

type TodoToolInput = {
  action: TodoAction;
  todo_id?: string;
  title?: string;
  description?: string;
  due_at?: string;
  priority?: "low" | "medium" | "high";
  status?: "pending" | "in_progress" | "completed" | "cancelled" | "all";
  tags?: string[];
  limit?: number;
};

type TodoItem = {
  todo_id: string;
  title: string;
  description?: string;
  status: "pending" | "in_progress" | "completed" | "cancelled";
  priority: "low" | "medium" | "high";
  due_at?: string;
  tags: string[];
  created_at: string;
  updated_at: string;
  completed_at?: string;
};

type TodoToolResult =
  | {
      status: "success";
      action: TodoAction;
      summary: string;
      todo?: TodoItem;
      todos?: TodoItem[];
      count?: number;
    }
  | {
      status: "failed";
      action: TodoAction;
      error: {
        code: string;
        message: string;
        recoverable: boolean;
      };
    };
```

Tool 注册：

```ts
const todoTool = {
  name: "todo",
  description:
    "Manage the todo list for the current user session. Use this tool to create, list, get, update, complete, or delete todo items. Todo items are scoped to the current session. Do not use it for reminders, calendar scheduling, notifications, or modifying todos from other sessions.",
  parameters: {
    type: "object",
    properties: {
      action: {
        type: "string",
        enum: ["create", "list", "get", "update", "complete", "delete", "clear_completed"],
        description: "Todo action to execute.",
      },
      todo_id: {
        type: "string",
        description: "Todo item id. Required for get, update, complete, and delete.",
      },
      title: {
        type: "string",
        description: "Todo title. Required for create. Optional for update.",
      },
      description: {
        type: "string",
        description: "Optional todo details.",
      },
      due_at: {
        type: "string",
        description: "Optional due date or datetime in ISO 8601 format.",
      },
      priority: {
        type: "string",
        enum: ["low", "medium", "high"],
        description: "Optional priority.",
      },
      status: {
        type: "string",
        enum: ["pending", "in_progress", "completed", "cancelled", "all"],
        description: "Status value or list filter.",
      },
      tags: {
        type: "array",
        items: {
          type: "string",
        },
        description: "Optional tags.",
      },
      limit: {
        type: "integer",
        minimum: 1,
        maximum: 100,
        description: "Maximum number of todo items to return for list.",
      },
    },
    required: ["action"],
    additionalProperties: false,
  },
};
```

## 17. 最小实现伪代码

```ts
async function runTodoTool(
  input: TodoToolInput,
  runtime: ToolRuntimeContext,
  repo: TodoRepository
): Promise<TodoToolResult> {
  const validation = validateTodoInput(input);
  if (!validation.ok) {
    return failed(input.action, validation.code, validation.message, true);
  }

  switch (input.action) {
    case "create": {
      const todo = await repo.create({
        sessionPk: runtime.sessionPk,
        userId: runtime.userId,
        title: input.title!,
        description: input.description,
        dueAt: input.due_at,
        priority: input.priority ?? "medium",
        tags: input.tags ?? [],
        sourceRunId: runtime.runId,
      });

      return {
        status: "success",
        action: "create",
        summary: `Todo created: ${todo.title}`,
        todo,
      };
    }

    case "list": {
      const todos = await repo.list({
        sessionPk: runtime.sessionPk,
        status: input.status ?? "pending",
        limit: input.limit ?? 20,
      });

      return {
        status: "success",
        action: "list",
        summary: `Found ${todos.length} todo item(s).`,
        todos,
        count: todos.length,
      };
    }

    case "complete": {
      const todo = await repo.complete({
        sessionPk: runtime.sessionPk,
        todoId: input.todo_id!,
      });

      if (!todo) {
        return failed("complete", "todo_not_found", "Todo item was not found in the current session.", true);
      }

      return {
        status: "success",
        action: "complete",
        summary: `Todo completed: ${todo.title}`,
        todo,
      };
    }

    default:
      return failed(input.action, "invalid_action", "Unsupported todo action.", true);
  }
}
```

## 18. 测试场景

Todo tool 至少覆盖这些测试：

| 场景 | 期望 |
| --- | --- |
| create 有 title | 创建成功 |
| create 缺少 title | 返回 `missing_title` |
| list 默认 pending | 只返回当前 session 未完成 todo |
| list all | 返回当前 session 全部未删除 todo |
| complete 有效 todo_id | 状态变为 completed |
| complete 不存在 todo_id | 返回 `todo_not_found` |
| update 空字段 | 返回 `empty_update` |
| delete 有效 todo_id | 软删除成功 |
| session A 创建 todo | session B 不可见 |
| LLM 传 user_id/session_id | schema 拒绝 |
| due_at 非法 | 返回 `invalid_due_at` |
| clear_completed | 删除当前 session 已完成 todo |

会话隔离测试：

```text
user_a/window_1 create: 查看上海天气
user_a/window_2 create: 写周报

list user_a/window_1
  -> 只看到 查看上海天气

list user_a/window_2
  -> 只看到 写周报
```

## 19. 设计原则

- `todo` 是有副作用工具，必须经过 Runtime 校验。
- 默认只操作当前 session 的 todo。
- LLM 不能指定用户或 session。
- `todo_id` 查询必须带 `session_pk`。
- 写入型 action 必须和 `session_pending_items` 同事务同步。
- `create` 必须有明确 title。
- `list` 必须限制返回数量。
- 工具返回要结构化，同时提供短摘要。
- final answer 只能在工具成功后声称已创建或已完成。

## 20. 总结

Todo tool 的推荐设计是：

- 名称：`todo`。
- 形态：一个工具，通过 `action` 参数区分 todolist 操作。
- 核心 action：`create`、`list`、`complete`。
- 扩展 action：`get`、`update`、`delete`、`clear_completed`。
- 作用域：默认当前 `user_id + session_id`。
- 存储：SQLite `todo_items` 表，通过 `session_pk` 隔离。
- 校验：Runtime 按 action 做必填参数和权限检查。
- 返回：结构化 result + 简短 summary。

这样既能满足最小可用 Agent 的 todolist 需求，又能保证多窗口 session 不串线。
