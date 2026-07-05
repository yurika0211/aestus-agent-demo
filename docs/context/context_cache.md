# LLM 上下文前缀缓存设计

本文档设计 Agent Runtime 中面向 LLM prompt cache 的上下文组织方案。核心思路是：把变化频率低的静态上下文放在 prompt 前缀，把每轮变化的动态上下文放在后缀，从而提高前缀缓存命中率，降低延迟和 token 成本。

一句话概括：

```text
越稳定、越通用、越跨请求复用的内容越靠前；越用户态、越本轮态、越工具结果态的内容越靠后。
```

## 1. 背景

很多 LLM 服务会对请求上下文做前缀缓存。当前请求如果和历史请求拥有相同的 token 前缀，模型服务可以复用这部分前缀的计算结果。

因此，prompt 的顺序会直接影响缓存率：

```text
高缓存率：
  静态系统指令
  -> 静态输出 schema
  -> 静态工具说明
  -> 半静态 session 摘要
  -> 当前用户输入
  -> 当前工具 observation

低缓存率：
  当前用户输入
  -> 动态 session 信息
  -> 静态系统指令
  -> 静态工具说明
```

如果动态内容放在最前面，后面的静态内容即使完全一样，也无法形成相同前缀。

## 2. 设计目标

本设计目标：

- 提高 LLM prompt 前缀缓存命中率。
- 降低多轮 Agent loop 的模型调用成本。
- 保持上下文语义清晰，不为了缓存牺牲判断质量。
- 避免把用户隐私、session 私有信息放入全局静态前缀。
- 让 ContextBuilder 能稳定、可测试地生成 prompt。
- 支持工具 schema、输出 schema、运行规则的版本化失效。

非目标：

- 不实现模型服务内部缓存。
- 不要求业务侧自己缓存 KV hidden states。
- 不把所有上下文都强行变成静态。
- 不为了缓存把必要动态信息移除。

## 3. 前缀缓存的基本原则

前缀缓存依赖“完全一致的前缀”。因此要注意：

- 文本顺序必须稳定。
- 字段顺序必须稳定。
- 工具列表顺序必须稳定。
- JSON 序列化必须稳定。
- 不要在前缀里放时间戳、run id、session id。
- 不要在前缀里放当前用户输入。
- 不要在前缀里放最近工具结果。
- 不要在前缀里放随机生成的示例或 trace id。

判断一个上下文块能不能放前面，可以问三个问题：

```text
1. 它是否跨用户、跨 session、跨 turn 都相同？
2. 它是否不包含用户隐私或业务私有数据？
3. 它是否能用版本号控制变更？
```

如果答案都是“是”，它适合放在前缀。

## 4. 上下文分层

建议把 LLM context 分成 5 层：

```text
L0 Global Static Context
L1 Tool Static Context
L2 Policy / Runtime Static Context
L3 Session Semi-static Context
L4 Turn / Step Dynamic Context
```

从前到后拼接：

```text
L0 -> L1 -> L2 -> L3 -> L4
```

越靠前，越稳定；越靠后，越动态。

## 5. L0 Global Static Context

L0 是全局静态上下文。它跨用户、跨 session、跨请求都应该保持一致。

适合放入：

- Agent 角色定义。
- Agent loop 基本行为规则。
- 输出必须结构化的要求。
- 不暴露内部思考的规则。
- final / tool_call / ask_user / stop 的选择规则。

不适合放入：

- 当前日期。
- 当前用户信息。
- 当前 session 信息。
- 当前工具结果。
- 动态配置值。
- 任何用户私有数据。

示例：

```text
You are the judgement module in an agent runtime.
Decide the next action based on the current goal, context, observations, and available tools.

Rules:
- Return final only when the goal is complete.
- Return tool_call only when a tool is needed and available.
- Return ask_user when required information is missing.
- Return stop when the task cannot continue safely.
- Do not expose internal reasoning.
- Return only JSON matching the AgentJudgement schema.
```

L0 应该尽量少改。每次修改都会导致缓存失效。

## 6. L1 Tool Static Context

L1 是工具定义上下文。它描述当前 runtime 允许 LLM 调用哪些工具。

适合放入：

- 工具名称。
- 工具描述。
- 参数 schema。
- 参数约束。
- 工具使用边界。

示例：

```json
{
  "tools": [
    {
      "name": "calculator",
      "description": "Evaluate a deterministic arithmetic expression and return the numeric result.",
      "parameters": {
        "type": "object",
        "properties": {
          "expression": {
            "type": "string"
          },
          "precision": {
            "type": "integer",
            "minimum": 0,
            "maximum": 12
          }
        },
        "required": ["expression"],
        "additionalProperties": false
      }
    }
  ]
}
```

工具上下文需要稳定序列化：

- 工具按名称排序。
- schema 字段顺序固定。
- description 不动态拼接。
- enabled 工具列表稳定。

如果不同请求暴露给 LLM 的工具不同，缓存会被分裂。MVP 阶段建议：

```text
tools.exposed == tools.enabled == ["calculator", "search", "todo"]。
静态工具上下文只渲染 tools.exposed。
Runtime 执行前仍检查 tools.enabled。
```

这样工具前缀更稳定，也避免把禁用工具暴露给模型。后续如果引入敏感工具，不能仅为了缓存把它放入公共前缀。

## 7. L2 Policy / Runtime Static Context

L2 是运行时策略和输出 schema。这部分比工具更偏 runtime 规则。

适合放入：

- `AgentJudgement` 输出 schema。
- action 类型定义。
- 错误处理原则。
- 工具调用安全规则。
- final answer 约束。
- context 收束判断标准。

示例：

```json
{
  "response_schema": {
    "oneOf": [
      {
        "type": "object",
        "required": ["type", "answer"],
        "properties": {
          "type": { "const": "final" },
          "answer": { "type": "string" }
        }
      },
      {
        "type": "object",
        "required": ["type", "tool", "arguments"],
        "properties": {
          "type": { "const": "tool_call" },
          "tool": { "type": "string" },
          "arguments": { "type": "object" }
        }
      }
    ]
  }
}
```

注意：

- 如果 schema 经常改，会降低缓存率。
- 需要用 `schema_version` 控制失效。
- 不要把当前 step、当前时间这类动态值混入 schema 区域。

## 8. L3 Session Semi-static Context

L3 是 session 半静态上下文。它比 L0-L2 更动态，但相比当前 turn 仍然稳定。

适合放入：

- session summary。
- 用户在该 session 内的偏好。
- 已确认长期事实。
- 当前任务的稳定目标。
- 已完成/未完成事项摘要。

不适合放入：

- 当前最新用户输入。
- 当前 step 的工具 observation。
- 每轮变化的 token usage。
- 细粒度 trace。

示例：

```json
{
  "session_context": {
    "summary": "用户正在让 Agent 查询天气并创建待办。之前已经确认城市是上海。",
    "known_facts": [
      "城市：上海",
      "用户希望把重要结果写入待办"
    ],
    "pending_items": [
      "查询今天的天气",
      "创建待办"
    ]
  }
}
```

L3 的缓存命中通常只在同一个 session 内受益。它不如 L0-L2 通用，但仍然比 L4 稳定。

## 9. L4 Turn / Step Dynamic Context

L4 是当前 turn 和当前 step 的动态上下文，必须放在最后。

包括：

- 当前用户输入。
- 当前 run id。
- 当前 step。
- 当前剩余预算。
- 最近工具 observation。
- 最近错误。
- 当前待执行的判断请求。

示例：

```json
{
  "current_turn": {
    "user_message": "那把这个结果记到明天的待办里",
    "remaining_steps": 6,
    "remaining_tool_calls": 3,
    "last_observation": {
      "tool": "search",
      "status": "success",
      "summary": "上海今天多云，28℃。"
    }
  }
}
```

L4 变化最频繁，不应该放到静态规则之前。

## 10. 推荐 Prompt 拼接顺序

推荐顺序：

```text
1. Global system instruction
2. Agent judgement rules
3. Output schema
4. Tool definitions
5. Tool usage rules
6. Final answer constraints
7. Session summary
8. Known facts
9. Pending items
10. Recent messages
11. Last observation
12. Current user message
13. Current runtime limits
```

更 cache-friendly 的布局：

```text
[STATIC_PREFIX]
  System role
  Agent loop rules
  Judgement rules
  Output schema
  Tool definitions
  Tool safety rules

[SEMI_STATIC_SESSION]
  Session summary
  Known facts
  Pending items

[DYNAMIC_SUFFIX]
  Recent messages
  Last observation
  Current user input
  Remaining budgets
```

不要这样排：

```text
[DYNAMIC]
  Current user input
  Current timestamp
  Session id

[STATIC]
  System role
  Tool schemas
  Output schema
```

这种顺序会让静态部分无法复用前缀缓存。

## 11. 消息级组织方式

如果使用 chat messages，可以把静态内容集中放在最前面的 system / developer messages。

示例：

```ts
const messages = [
  {
    role: "system",
    content: renderGlobalStaticPrefix(),
  },
  {
    role: "system",
    content: renderToolStaticPrefix(toolRegistry),
  },
  {
    role: "system",
    content: renderOutputSchemaPrefix(schema),
  },
  {
    role: "user",
    content: renderSessionContext(session),
  },
  {
    role: "user",
    content: renderDynamicContext(turn, state),
  },
];
```

关键要求：

- 前三个 message 要尽量稳定。
- 不要把当前时间插入第一个 system message。
- 不要把 session id 插入工具 schema message。
- 不要随机改变工具顺序。

## 12. 结构化上下文模板

推荐使用显式 section，而不是散文拼接。

模板：

```text
<static_instructions version="agent-judgement-v1">
...
</static_instructions>

<tool_definitions version="tools-v1">
...
</tool_definitions>

<response_schema version="judgement-schema-v1">
...
</response_schema>

<session_context>
...
</session_context>

<dynamic_context>
...
</dynamic_context>
```

这种方式有两个好处：

- 静态块边界清晰，便于版本化。
- 测试时可以分别 snapshot 每个 section。

## 13. 稳定序列化

前缀缓存对 token 级差异敏感，所以序列化必须稳定。

建议：

- JSON key 排序固定。
- 数组顺序固定。
- 工具按 `name` 排序。
- schema 按固定模板输出。
- 空字段统一省略或统一输出，不要混用。
- 换行、缩进、标点保持稳定。
- 版本号只在确实变更时修改。

TypeScript 示例：

```ts
function stableStringify(value: unknown): string {
  return JSON.stringify(sortKeysDeep(value), null, 2);
}

function sortTools(tools: ToolDefinition[]): ToolDefinition[] {
  return [...tools].sort((a, b) => a.name.localeCompare(b.name));
}
```

不要这样：

```ts
JSON.stringify(obj)
```

如果对象 key 来源不稳定，输出顺序可能变化，影响缓存。

## 14. 版本化与失效策略

静态前缀需要版本号。

建议版本：

```ts
type PromptPrefixVersion = {
  agentInstructionVersion: string;
  toolSchemaVersion: string;
  responseSchemaVersion: string;
  policyVersion: string;
};
```

示例：

```json
{
  "agentInstructionVersion": "agent-instruction-v1",
  "toolSchemaVersion": "tools-v3",
  "responseSchemaVersion": "judgement-schema-v2",
  "policyVersion": "runtime-policy-v1"
}
```

触发失效的情况：

- system instruction 修改。
- 工具新增、删除或 schema 修改。
- 输出 schema 修改。
- 安全策略修改。
- final answer 约束修改。

不应该触发全局静态前缀失效的情况：

- 当前用户输入变化。
- session summary 变化。
- 工具 observation 变化。
- step 数变化。

## 15. ContextBuilder 设计

建议把 prompt 构建拆成多个 builder：

```ts
class ContextBuilder {
  buildMessages(input: BuildContextInput): LlmMessage[] {
    return [
      this.staticPrefixBuilder.buildSystemInstruction(),
      this.staticPrefixBuilder.buildToolDefinitions(input.tools),
      this.staticPrefixBuilder.buildResponseSchema(),
      this.sessionContextBuilder.build(input.session),
      this.dynamicContextBuilder.build(input.turn, input.state),
    ];
  }
}
```

模块拆分：

| 模块 | 职责 |
| --- | --- |
| `StaticPrefixBuilder` | 生成全局静态前缀 |
| `ToolPrefixBuilder` | 生成稳定工具 schema |
| `SchemaPrefixBuilder` | 生成输出 schema |
| `SessionContextBuilder` | 生成 session 半静态上下文 |
| `DynamicContextBuilder` | 生成当前 turn / step 上下文 |
| `PromptCacheMetrics` | 记录缓存命中相关指标 |

## 16. 静态前缀缓存 Key

业务侧不一定能控制模型服务内部缓存，但可以维护自己的 prefix hash，用于观测和调试。

建议：

```ts
type PromptCacheKey = {
  staticPrefixHash: string;
  sessionPrefixHash?: string;
  model: string;
  version: PromptPrefixVersion;
};
```

生成方式：

```ts
const staticPrefix = [
  renderGlobalStaticPrefix(),
  renderToolDefinitions(tools),
  renderResponseSchema(schema),
].join("\n\n");

const staticPrefixHash = sha256(staticPrefix);
```

这个 hash 不用于替代 LLM 服务缓存，而是用于确认：

- 是否不同请求真的共享了相同静态前缀。
- 最近改动是否导致缓存失效。
- 工具 schema 是否被无意中动态化。

## 17. 缓存指标

建议记录这些指标：

| 指标 | 说明 |
| --- | --- |
| `static_prefix_tokens` | 静态前缀 token 数 |
| `dynamic_suffix_tokens` | 动态后缀 token 数 |
| `static_prefix_hash` | 静态前缀 hash |
| `session_prefix_hash` | session 半静态上下文 hash |
| `cached_input_tokens` | 模型服务返回的缓存 token 数，如果可用 |
| `input_tokens` | 总输入 token 数 |
| `cache_ratio` | `cached_input_tokens / input_tokens` |

如果模型服务返回 cached token usage，可以直接记录：

```json
{
  "inputTokens": 8200,
  "cachedInputTokens": 6100,
  "cacheRatio": 0.74,
  "staticPrefixHash": "sha256:abc..."
}
```

如果服务不返回 cached token，也可以用 hash 和 token 估算静态前缀复用情况。

## 18. 当前 Agent 的推荐上下文布局

结合当前项目，推荐 judgement 调用的上下文布局如下：

```text
SYSTEM MESSAGE 1: Global Agent Runtime Rules
  - 你是 Agent Runtime 的判断模块
  - action 选择规则
  - 不暴露内部思考
  - 只能输出 JSON

SYSTEM MESSAGE 2: Output Schema
  - final
  - tool_call
  - ask_user
  - stop

SYSTEM MESSAGE 3: Tool Definitions
  - calculator schema
  - search schema
  - todo schema

USER MESSAGE 1: Session Context
  - session summary
  - known facts
  - pending items

USER MESSAGE 2: Dynamic Context
  - current user message
  - recent messages
  - last observation
  - remaining steps
  - remaining tool calls
```

更严格的缓存顺序：

```text
Global Rules -> Response Schema -> Tool Definitions -> Session Summary -> Recent Messages -> Current Turn
```

如果工具 schema 很长，而且绝大多数请求都会使用同一组工具，它应该尽量靠前。

## 19. 示例：高缓存率 Prompt

```text
<static_instructions version="agent-v1">
你是 Agent Runtime 的判断模块。你只能输出 JSON action。
...
</static_instructions>

<response_schema version="judgement-v1">
{
  "type": "final | tool_call | ask_user | stop",
  ...
}
</response_schema>

<tool_definitions version="tools-v1">
[
  {
    "name": "calculator",
    ...
  },
  {
    "name": "search",
    ...
  },
  {
    "name": "todo",
    ...
  }
]
</tool_definitions>

<session_context>
{
  "summary": "用户正在处理天气和待办事项。",
  "knownFacts": ["城市是上海"],
  "pendingItems": ["查询天气", "创建待办"]
}
</session_context>

<dynamic_context>
{
  "currentUserMessage": "那把这个结果记到明天的待办里",
  "lastObservation": {
    "tool": "search",
    "status": "success",
    "summary": "上海今天多云，28℃"
  },
  "remainingSteps": 6,
  "remainingToolCalls": 3
}
</dynamic_context>
```

前三段在大量请求中可以稳定复用。

## 20. 示例：低缓存率 Prompt

```text
<dynamic_context>
{
  "runId": "run_20260705_213012",
  "currentUserMessage": "那把这个结果记到明天的待办里",
  "timestamp": "2026-07-05T21:30:12+08:00"
}
</dynamic_context>

<tool_definitions>
...
</tool_definitions>

<static_instructions>
...
</static_instructions>
```

这里第一段每次都变，后面的工具定义和系统指令即使相同，也无法形成相同前缀。

## 21. 动态信息处理规则

动态信息不要删除，但要放后面。

| 动态信息 | 处理方式 |
| --- | --- |
| 当前用户输入 | 放在最后的 dynamic context |
| 当前时间 | 只在任务需要时放入 dynamic context |
| sessionId | 不给 LLM，Runtime 内部使用 |
| runId | 不给 LLM，trace 内部使用 |
| step | 放 dynamic context |
| remaining budget | 放 dynamic context |
| last observation | 放 dynamic context |
| recent errors | 放 dynamic context |

如果当前时间是必要信息，例如“今天上海天气”，可以传：

```json
{
  "currentDate": "2026-07-05",
  "timezone": "Asia/Shanghai"
}
```

不要把完整高精度 timestamp 放进静态前缀。

## 22. 工具 Schema 的放置策略

工具 schema 通常较长，适合放在前缀。但要处理两个问题：

### 22.1 工具白名单变化

如果不同用户可用工具不同，工具前缀会变化，缓存率下降。

可选策略：

| 策略 | 优点 | 缺点 |
| --- | --- | --- |
| 每次只放可用工具 | 安全、精确 | 缓存分裂 |
| 放基础公共工具 | 缓存稳定 | 只适合所有用户都可用的工具 |
| 按工具包分组 | 平衡缓存和权限 | 实现稍复杂 |

MVP 推荐：

```text
只实现基础公共工具包：calculator、search、todo。
tools.exposed 和 tools.enabled 默认相同。
这三个工具按固定顺序出现在工具前缀。
```

### 22.2 工具描述变化

工具描述一旦频繁调整，缓存会失效。

建议：

- 工具 description 版本化。
- 工具 schema 固定模板生成。
- 不在 description 中拼接动态配置。
- 动态限制放在后面的 runtime limits 中。

## 23. Session Summary 的位置

Session summary 是半静态内容，通常放在静态前缀之后、动态当前轮之前。

原因：

- 它只在当前 session 内复用。
- 它变化频率低于当前用户输入。
- 它包含用户私有信息，不应该进入全局静态前缀。

顺序：

```text
Global static prefix
Tool static prefix
Response schema prefix
Session summary
Recent messages
Current turn
```

当 session summary 更新时，只影响 L3 之后的缓存，不影响 L0-L2 的全局静态前缀。

## 24. Recent Messages 的位置

recent messages 通常比 session summary 更动态，应该放在更靠后的位置。

建议：

- 最近 3-5 轮放在 session summary 后面。
- 如果最近消息很多，先摘要再放入。
- 工具消息只保留关键 observation。
- 用户当前输入永远放在最后。

原因：

- recent messages 每轮都会增长。
- 放太前会破坏后面静态内容缓存。
- 放后面不影响 L0-L2 的缓存。

## 25. Agent Loop 多 Step 中的缓存收益

一次用户请求可能触发多次 judgement：

```text
Step 1: 判断 -> tool_call search
Step 2: observation -> 判断 -> tool_call todo
Step 3: observation -> 判断 -> final
```

在这三次模型调用中：

- L0 全局规则相同。
- L1 工具 schema 相同。
- L2 输出 schema 相同。
- L3 session summary 大概率相同。
- L4 last observation 和 step 会变化。

因此只要 prompt 顺序正确，多 step loop 可以显著复用前缀缓存。

## 26. 与 Context 压缩的关系

Context 压缩也要考虑缓存顺序。

压缩前：

```text
Static Prefix -> Session Summary -> Recent Messages -> Dynamic Context
```

压缩后：

```text
Static Prefix -> Updated Session Summary -> Recent Messages -> Dynamic Context
```

注意：

- 不要因为压缩改动静态前缀。
- 压缩只作用于 L3/L4。
- 压缩摘要格式要稳定。
- 摘要更新不要带随机表达。

如果使用 LLM 做摘要，摘要文本每次可能有细微差异，导致 session 级缓存降低。这是可接受的，因为它不影响 L0-L2 的全局缓存。

## 27. 安全与隐私

为了缓存率，不要把用户信息放进全局静态前缀。

禁止进入 L0-L2：

- 用户姓名。
- 用户 ID。
- session ID。
- 用户输入。
- 工具返回的个人数据。
- todo 内容。
- search 查询内容。
- 文件内容。
- API key。

用户相关内容只能进入：

- L3 session context。
- L4 dynamic context。
- trace store。

这样既能提高全局静态缓存率，也能避免把私有信息混入跨请求共享前缀。

## 28. 测试方案

需要测试 ContextBuilder 是否稳定生成前缀。

### 28.1 静态前缀稳定性测试

同一配置下，多次构建 static prefix，hash 必须一致。

```ts
expect(buildStaticPrefix(config)).toEqual(buildStaticPrefix(config));
expect(hash(buildStaticPrefix(config))).toBe(expectedHash);
```

### 28.2 动态内容不污染静态前缀

不同用户输入下，static prefix hash 必须一致。

```ts
const a = buildContext({ message: "帮我算 1+1" });
const b = buildContext({ message: "帮我查天气" });

expect(a.staticPrefixHash).toBe(b.staticPrefixHash);
```

### 28.3 工具顺序稳定

工具注册顺序不同，输出前缀仍一致。

```ts
const toolsA = [calculator, search, todo];
const toolsB = [todo, calculator, search];

expect(renderToolDefinitions(toolsA)).toBe(renderToolDefinitions(toolsB));
```

### 28.4 动态上下文位于后缀

检查当前用户输入没有出现在静态前缀里。

```ts
expect(staticPrefix).not.toContain(currentUserMessage);
expect(dynamicSuffix).toContain(currentUserMessage);
```

## 29. MVP 实现建议

MVP 阶段可以先实现这些：

- `StaticPrefixBuilder`
- `ToolPrefixBuilder`
- `DynamicContextBuilder`
- `staticPrefixHash`
- 稳定工具排序
- 当前用户输入放最后
- last observation 放最后
- session summary 放静态工具之后
- trace 中记录 prefix hash

最小结构：

```ts
type BuiltLlmContext = {
  messages: LlmMessage[];
  staticPrefixHash: string;
  sessionPrefixHash?: string;
  stats: {
    staticPrefixChars: number;
    dynamicSuffixChars: number;
  };
};
```

最小拼接：

```ts
function buildLlmContext(input: BuildContextInput): BuiltLlmContext {
  const staticPrefix = [
    renderAgentRules(),
    renderResponseSchema(),
    renderToolDefinitions(input.tools),
  ].join("\n\n");

  const sessionContext = renderSessionContext(input.session);
  const dynamicContext = renderDynamicContext(input.turn, input.state);

  return {
    messages: [
      { role: "system", content: staticPrefix },
      { role: "user", content: sessionContext },
      { role: "user", content: dynamicContext },
    ],
    staticPrefixHash: sha256(staticPrefix),
    sessionPrefixHash: sha256(sessionContext),
    stats: {
      staticPrefixChars: staticPrefix.length,
      dynamicSuffixChars: dynamicContext.length,
    },
  };
}
```

## 30. 常见误区

| 误区 | 问题 | 推荐做法 |
| --- | --- | --- |
| 把当前用户输入放最前面 | 破坏后续全部缓存 | 当前输入放最后 |
| 在 system prompt 里拼接当前时间 | 每次请求前缀都变 | 时间放 dynamic context |
| 工具 schema 按注册顺序输出 | 注册顺序变化导致缓存失效 | 按工具名排序 |
| 把 session id 放进静态规则 | 每个 session 都不同 | session id 只给 Runtime |
| 每轮重写工具描述 | 工具前缀频繁失效 | 工具描述版本化 |
| 把完整 trace 放进 prompt | 噪声大且动态 | 只放 trace summary |
| 为了缓存移除必要 observation | 判断质量下降 | observation 放后缀 |

## 31. 总结

在 Agent Runtime 中，上下文缓存友好的核心设计是：

```text
Global Static -> Tool Static -> Schema Static -> Session Semi-static -> Turn Dynamic -> Step Dynamic
```

具体原则：

- 静态规则、工具 schema、输出 schema 放最前。
- session summary 放中间。
- 当前用户输入、last observation、step、budget 放最后。
- 稳定序列化所有静态块。
- 用版本号和 hash 管理前缀变更。
- trace 记录缓存相关指标。
- 不为了缓存泄露用户数据或移除必要动态信息。

这样可以在不改变 Agent 行为语义的前提下，提高多轮 judgement 调用和跨请求调用的前缀缓存命中率。
