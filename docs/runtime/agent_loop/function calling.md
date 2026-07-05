# Agent Loop 工具注册中心与 Function Calling 设计参数

本文说明当前 agent loop 中工具注册中心和 function calling 的设计参数。目标是让工具能力和循环控制解耦：新增、删除或修改工具时，尽量只调整 `tools` 包和注册配置，不改 agent loop 主流程。

当前 MVP 采用简单策略：

```text
启动时全量加载启用工具 -> 每轮把工具 schema 暴露给模型 -> 模型输出结构化 tool_call -> 运行时校验 -> 工具执行 -> observation 回写 state
```

不做动态按需加载，不做并行工具调用。这样实现边界更清楚，也更容易测试。

## 1. 设计目标

工具注册中心要解决的问题：

- 统一管理工具名称、描述、参数 schema 和执行函数。
- 让 agent loop 不依赖具体工具实现。
- 给模型提供稳定的 function calling 描述。
- 在执行前做参数校验、权限校验、预算校验和风险校验。
- 把工具执行结果转换为结构化 observation。
- 为 trace、测试和错误恢复提供统一记录格式。

function calling 要解决的问题：

- 让模型在 `final`、`tool_call`、`ask_user` 和 `stop` 之间做结构化选择。
- 避免从自然语言中硬解析工具名和参数。
- 限制模型只能调用已注册、已启用、允许当前 session 使用的工具。
- 把工具调用结果作为下一轮判断的事实输入，而不是直接当最终答案。

## 2. 模块位置

在当前 agent loop 中，工具注册中心位于运行时初始化阶段，工具调用执行器位于 loop 的 action 执行阶段。

```text
UserInput
  -> AgentState
  -> ContextBuilder
  -> ModelClient
  -> DecisionParser
  -> PolicyGuard
  -> ToolRegistry
  -> ToolExecutor
  -> Observation
  -> StateUpdater
  -> ResultBuilder
```

推荐模块职责：

| 模块 | 职责 |
| --- | --- |
| `ToolRegistry` | 注册、查询、导出工具 schema |
| `ToolDefinition` | 描述单个工具的元数据、schema、执行函数 |
| `ToolExecutor` | 统一执行工具，处理超时、重试、错误和 observation |
| `DecisionParser` | 解析模型输出，识别 `final`、`tool_call`、`ask_user`、`stop` |
| `PolicyGuard` | 判断当前 tool call 是否允许执行 |
| `TraceLogger` | 记录工具调用和结果 |

## 3. 工具注册中心参数

注册中心负责保存所有可用工具，但不是所有工具都一定暴露给模型。暴露范围应由配置、权限和 session 状态共同决定。

推荐注册中心配置：

```ts
type ToolRegistryConfig = {
  exposedTools: string[];
  enabledTools: string[];
  loadMode: "eager" | "lazy";
  allowParallel: boolean;
  validateOnRegister: boolean;
  duplicateNamePolicy: "throw" | "override" | "ignore";
  exposeDisabledTools: boolean;
  defaultTimeoutMs: number;
  defaultMaxRetries: number;
  defaultResultMaxChars: number;
  traceArgs: boolean;
  traceResult: boolean;
};
```

参数说明：

| 参数 | 推荐值 | 说明 |
| --- | --- | --- |
| `exposedTools` | `["calculator", "search", "todo"]` | 暴露给 LLM 的工具 schema 白名单 |
| `enabledTools` | `["calculator", "search", "todo"]` | Runtime 允许执行的工具白名单 |
| `loadMode` | `eager` | MVP 启动时全量加载工具 |
| `allowParallel` | `false` | MVP 串行执行，避免状态合并复杂化 |
| `validateOnRegister` | `true` | 注册时校验工具定义是否完整 |
| `duplicateNamePolicy` | `throw` | 工具重名直接失败，避免模型路由歧义 |
| `exposeDisabledTools` | `false` | 禁用工具默认不暴露给模型 |
| `defaultTimeoutMs` | `5000` | 工具默认超时 |
| `defaultMaxRetries` | `1` | 工具默认重试次数 |
| `defaultResultMaxChars` | `4000` | 单个工具结果进入上下文的最大字符数 |
| `traceArgs` | `true` | 是否记录工具参数 |
| `traceResult` | `true` | 是否记录工具结果摘要 |

当前设计选择 `eager` 全量加载，因为工具数量少，且可以在启动时尽早发现 schema 错误。后续如果工具很多，再引入按任务动态选择工具。

## 4. 工具定义参数

每个工具注册时都应提供完整的 `ToolDefinition`。

```ts
type ToolDefinition<TInput = unknown, TResult = unknown> = {
  name: string;
  version: string;
  description: string;
  parameters: JsonSchema;
  outputSchema?: JsonSchema;
  execute: ToolHandler<TInput, TResult>;
  enabled: boolean;
  sideEffect: "none" | "read" | "write" | "external";
  riskLevel: "low" | "medium" | "high";
  idempotent: boolean;
  timeoutMs?: number;
  maxRetries?: number;
  resultMaxChars?: number;
  tags?: string[];
  examples?: ToolCallExample[];
  policy?: ToolPolicy;
};
```

字段说明：

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `name` | 是 | 工具稳定名称，模型通过它发起调用 |
| `version` | 是 | 工具 schema 或行为版本 |
| `description` | 是 | 暴露给模型的能力说明 |
| `parameters` | 是 | JSON Schema 参数定义 |
| `outputSchema` | 否 | 工具结果 schema，便于测试和校验 |
| `execute` | 是 | 实际执行函数，不暴露给模型 |
| `enabled` | 是 | 是否启用 |
| `sideEffect` | 是 | 工具副作用类型 |
| `riskLevel` | 是 | 默认风险等级 |
| `idempotent` | 是 | 重试是否安全 |
| `timeoutMs` | 否 | 覆盖默认超时 |
| `maxRetries` | 否 | 覆盖默认重试次数 |
| `resultMaxChars` | 否 | 覆盖默认结果截断长度 |
| `tags` | 否 | 工具分类，例如 `math`、`search`、`todo` |
| `examples` | 否 | 给模型或测试使用的调用示例 |
| `policy` | 否 | 工具级权限和安全策略 |

注意：`execute`、内部权限规则、密钥、服务地址等运行时字段不能暴露给模型。模型只需要看到 `name`、`description`、`parameters` 和少量示例。

## 5. 工具名称参数

工具名称必须稳定、简短、唯一。

命名规则：

- 使用小写英文。
- 使用下划线分隔，例如 `read_docs`。
- 不包含版本号，例如不要叫 `search_v2`。
- 不包含实现细节，例如不要叫 `python_calculator`。
- 不使用模糊词，例如 `helper`、`misc`、`do_anything`。

当前 MVP 推荐工具：

| 工具名 | 用途 | 副作用 | 风险 |
| --- | --- | --- | --- |
| `calculator` | 确定性数学计算 | `none` | `low` |
| `search` | 检索 mock 或文档数据 | `read` | `low` |
| `todo` | 创建、查询或更新待办 | `write` | `medium` |

如果后续增加 `read_docs` 或 `weather`，也应按同一套注册参数接入。

## 6. 工具描述参数

`description` 是模型选择工具的重要依据。它需要说明三件事：

- 工具能做什么。
- 什么时候应该调用。
- 什么时候不应该调用。

示例：

```ts
const calculatorDescription =
  "Evaluate a deterministic arithmetic expression and return the numeric result. " +
  "Use for exact arithmetic, percentages, powers, roots, and numeric intermediate computations. " +
  "Do not use for symbolic proof, code execution, external data lookup, or expressions with side effects.";
```

描述不应该写得过宽。比如 `calculator` 不是“数学专家”，`search` 不是“上网万能搜索”，`todo` 不是“任意数据库写入工具”。

## 7. 参数 Schema 设计

工具参数必须使用 JSON Schema 描述，并开启严格模式。

推荐规则：

- `type` 必须是 `object`。
- 明确列出 `properties`。
- 明确列出 `required`。
- 设置 `additionalProperties: false`。
- 对字符串长度、数字范围、枚举值做限制。
- 参数描述要写清楚单位、格式和边界。

示例：

```ts
const calculatorParameters = {
  type: "object",
  properties: {
    expression: {
      type: "string",
      description: "A deterministic arithmetic expression to evaluate.",
      minLength: 1,
      maxLength: 512
    },
    precision: {
      type: "integer",
      description: "Optional number of decimal places to round the result to.",
      minimum: 0,
      maximum: 12
    }
  },
  required: ["expression"],
  additionalProperties: false
};
```

参数 schema 是执行前校验的依据，不只是给模型看的文档。

## 8. Function Calling 暴露格式

传给模型的工具列表应由注册中心导出，格式只包含模型需要知道的字段。

```ts
type ModelToolSpec = {
  type: "function";
  function: {
    name: string;
    description: string;
    parameters: JsonSchema;
  };
};
```

导出逻辑：

```ts
function listModelTools(state: AgentState): ModelToolSpec[] {
  return registry
    .listEnabled()
    .filter((tool) => policyGuard.canExpose(tool, state))
    .map((tool) => ({
      type: "function",
      function: {
        name: tool.name,
        description: tool.description,
        parameters: tool.parameters
      }
    }));
}
```

不要把这些内容暴露给模型：

- `execute` 函数。
- API key。
- 内部服务地址。
- 文件系统真实边界。
- 用户权限明细。
- trace 配置。
- 工具内部实现语言。

## 9. 模型决策结构

模型输出应被解析为结构化 `AgentDecision`。

```ts
type AgentDecision =
  | {
      type: "final";
      answer: string;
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
      missing_information?: string[];
      reason?: string;
    }
  | {
      type: "stop";
      reason: string;
      message?: string;
    };
```

MVP 支持：

- `final`
- `tool_call`
- `ask_user`
- `stop`

模型的自然语言解释不能直接驱动工具执行，必须先转成上述结构。

## 10. Tool Call 参数

一次工具调用建议包含这些字段：

```ts
type ToolCall = {
  id: string;
  name: string;
  arguments: Record<string, unknown>;
  source: "model" | "system";
  step: number;
  createdAt: string;
};
```

字段说明：

| 字段 | 说明 |
| --- | --- |
| `id` | 单次调用唯一 ID，用于 trace 和去重 |
| `name` | 工具名称，必须存在于注册中心 |
| `arguments` | 模型生成的参数，必须通过 schema 校验 |
| `source` | 调用来源，MVP 主要是 `model` |
| `step` | 当前 loop 步数 |
| `createdAt` | 调用生成时间 |

`id` 可以由运行时生成，不依赖模型输出。这样更容易保证唯一性。

## 11. 调用校验流程

工具执行前必须经过代码层校验。

```text
解析模型输出
  -> 判断 action 类型
  -> 检查工具是否存在
  -> 检查工具是否启用
  -> 检查参数是否符合 schema
  -> 检查 agent 预算
  -> 检查工具权限和风险
  -> 检查是否重复无效调用
  -> 执行工具
  -> 生成 observation
```

伪代码：

```ts
async function handleToolCall(decision: ToolCallDecision, state: AgentState) {
  const tool = registry.get(decision.tool);
  if (!tool || !tool.enabled) {
    return observationBuilder.failed("tool_not_found", "Tool is not registered or enabled");
  }

  const schemaResult = schemaValidator.validate(tool.parameters, decision.arguments);
  if (!schemaResult.ok) {
    return observationBuilder.failed("invalid_arguments", schemaResult.message);
  }

  const toolCall = toToolCall(decision, state);
  const policyResult = policyGuard.checkToolCall(tool, toolCall, state);
  if (!policyResult.allowed) {
    return observationBuilder.failed("policy_rejected", policyResult.reason);
  }

  return toolExecutor.run(tool, toolCall, state);
}
```

其中 `toToolCall` 负责把扁平 judgement 转成执行器使用的 `ToolCall` 记录：

```ts
function toToolCall(decision: ToolCallDecision, state: AgentState): ToolCall {
  return {
    id: decision.tool_call_id ?? idGenerator.toolCall(),
    name: decision.tool,
    arguments: decision.arguments,
    source: "model",
    step: state.step,
    createdAt: now(),
  };
}
```

模型不能通过 prompt 绕过这些校验。

## 12. Policy 参数

工具级策略用于判断工具在当前状态下能不能执行。

```ts
type ToolPolicy = {
  requiresConfirmation: boolean;
  allowedSessions?: string[];
  allowedUsers?: string[];
  maxCallsPerRun?: number;
  maxCallsPerSession?: number;
  sideEffectAllowed?: boolean;
  riskLevelOverride?: "low" | "medium" | "high";
};
```

常见策略：

| 场景 | 策略 |
| --- | --- |
| 只读工具 | 默认允许，但仍受预算限制 |
| 写入工具 | 检查 `goal.sideEffectsAllowed` |
| 高风险工具 | 需要用户确认 |
| 重复失败调用 | 拒绝或触发停止 |
| 超出调用次数 | 返回 `budget_exceeded` |

当前 MVP 可以先实现：

- 工具白名单。
- `sideEffectAllowed` 检查。
- 最大工具调用次数。
- 连续失败停止。

## 13. Tool Executor 参数

执行器负责统一包装工具运行。

```ts
type ToolExecutorConfig = {
  defaultTimeoutMs: number;
  defaultMaxRetries: number;
  allowParallel: boolean;
  stopOnToolError: boolean;
  resultMaxChars: number;
};
```

执行器行为：

- 根据工具配置计算最终超时时间。
- 对可重试错误执行有限重试。
- 对非幂等工具默认不自动重试。
- 捕获异常并转换为 observation。
- 截断过长结果。
- 记录 trace。
- 更新 tool call 计数和错误计数。

重试规则：

| 条件 | 是否重试 |
| --- | --- |
| 工具 `idempotent = true` 且错误可恢复 | 可以重试 |
| 工具 `idempotent = false` | 默认不重试 |
| schema 校验失败 | 不重试 |
| policy 拒绝 | 不重试 |
| 超时 | 可按工具配置重试 |
| 内部异常 | 视 `recoverable` 决定 |

## 14. Observation 结构

工具执行结果不能只是一段字符串，应统一转换为 `ToolObservation`。

```ts
type ToolObservation = {
  id: string;
  toolCallId: string;
  toolName: string;
  status: "success" | "failed" | "timeout" | "rejected";
  inputSummary: string;
  output?: unknown;
  outputSummary?: string;
  error?: {
    code: string;
    message: string;
    recoverable: boolean;
  };
  durationMs: number;
  attempts: number;
  truncated: boolean;
  createdAt: string;
};
```

字段说明：

| 字段 | 说明 |
| --- | --- |
| `id` | observation 唯一 ID |
| `toolCallId` | 对应的工具调用 ID |
| `toolName` | 工具名称 |
| `status` | 执行状态 |
| `inputSummary` | 参数摘要，避免日志过长 |
| `output` | 结构化结果 |
| `outputSummary` | 给模型和 trace 使用的摘要 |
| `error` | 结构化错误 |
| `durationMs` | 执行耗时 |
| `attempts` | 实际尝试次数 |
| `truncated` | 结果是否被截断 |
| `createdAt` | 观察结果生成时间 |

下一轮 context 应优先使用 `outputSummary` 和结构化关键字段，不要无脑塞入完整 `output`。

## 15. 错误码

工具调用层建议统一错误码。

| 错误码 | 含义 | 是否可恢复 |
| --- | --- | --- |
| `tool_not_found` | 工具不存在或未启用 | 否 |
| `invalid_arguments` | 参数不符合 schema | 是 |
| `policy_rejected` | 权限或风险策略拒绝 | 否 |
| `budget_exceeded` | 超出工具调用预算 | 否 |
| `timeout` | 工具执行超时 | 可视工具而定 |
| `tool_failed` | 工具返回失败 | 可视工具而定 |
| `internal_error` | 执行器内部异常 | 否 |
| `duplicate_call` | 重复无效调用 | 是 |

错误信息要短，并能指导模型下一轮修正。例如参数缺失时说明缺哪个字段。

## 16. State 更新参数

工具调用完成后，需要把 decision 和 observation 写回 state。

```ts
type ToolRuntimeStatePatch = {
  toolCallsAppend: ToolCall;
  observationsAppend: ToolObservation;
  incrementStep: boolean;
  incrementToolCallCount: boolean;
  consecutiveErrorsDelta: number;
  factsAppend?: string[];
};
```

更新规则：

- 每次模型决策消耗一个 step。
- 成功工具调用增加 `toolCallCount`。
- 失败 observation 增加连续错误计数。
- 成功 observation 可抽取事实写入 `facts`。
- 写入型工具成功后，要更新 session 持久化状态。
- 过长 observation 要在进入 context 前摘要化。

## 17. Trace 参数

trace 至少记录工具调用生命周期。

```ts
type ToolTraceEvent =
  | {
      type: "tool_call_requested";
      runId: string;
      step: number;
      toolCallId: string;
      toolName: string;
      argumentsSummary: string;
    }
  | {
      type: "tool_call_completed";
      runId: string;
      step: number;
      toolCallId: string;
      toolName: string;
      status: string;
      durationMs: number;
      outputSummary?: string;
      errorCode?: string;
    };
```

trace 配置：

| 参数 | 推荐值 | 说明 |
| --- | --- | --- |
| `traceArgs` | `true` | 记录参数摘要 |
| `traceResult` | `true` | 记录结果摘要 |
| `redactSecrets` | `true` | 敏感信息脱敏 |
| `includeFullOutput` | `false` | 默认不记录完整结果 |
| `includeModelReason` | `true` | 可以记录模型选择工具的原因摘要 |

线上环境要避免完整记录用户隐私、密钥、系统提示词和大段工具输出。

## 18. Context 构建参数

function calling 需要向模型提供工具列表，但上下文应保持克制。

Context 中建议包含：

- 当前 goal。
- 当前可用工具 schema。
- 最近 tool observation 摘要。
- 最近错误和可恢复提示。
- 当前预算剩余情况。
- 输出必须是结构化 action 的要求。

不建议包含：

- 工具内部实现。
- 禁用工具列表。
- 完整历史工具输出。
- 权限系统细节。
- 运行时密钥或环境变量。

工具结果进入上下文时建议结构：

```json
{
  "tool": "calculator",
  "status": "success",
  "summary": "Expression (1280 * 0.15) + 36 evaluated to 228",
  "data": {
    "result": 228
  }
}
```

## 19. 当前 MVP 工具定义示例

### 19.1 Calculator

```ts
const calculatorTool: ToolDefinition = {
  name: "calculator",
  version: "1.0.0",
  description:
    "Evaluate a deterministic arithmetic expression and return the numeric result. Do not use for code execution or external data lookup.",
  parameters: {
    type: "object",
    properties: {
      expression: {
        type: "string",
        minLength: 1,
        maxLength: 512,
        description: "A deterministic arithmetic expression to evaluate."
      },
      precision: {
        type: "integer",
        minimum: 0,
        maximum: 12,
        description: "Optional number of decimal places to round the result to."
      }
    },
    required: ["expression"],
    additionalProperties: false
  },
  enabled: true,
  sideEffect: "none",
  riskLevel: "low",
  idempotent: true,
  timeoutMs: 1000,
  maxRetries: 0,
  execute: runCalculator
};
```

### 19.2 Search

```ts
const searchTool: ToolDefinition = {
  name: "search",
  version: "1.0.0",
  description:
    "Search the configured mock or document index and return the most relevant results. Use when the answer requires information not already present in the conversation.",
  parameters: {
    type: "object",
    properties: {
      query: {
        type: "string",
        minLength: 1,
        maxLength: 500,
        description: "Search query."
      },
      topK: {
        type: "integer",
        minimum: 1,
        maximum: 10,
        description: "Maximum number of results to return."
      }
    },
    required: ["query"],
    additionalProperties: false
  },
  enabled: true,
  sideEffect: "read",
  riskLevel: "low",
  idempotent: true,
  timeoutMs: 3000,
  maxRetries: 1,
  resultMaxChars: 4000,
  execute: runSearch
};
```

### 19.3 Todo

```ts
const todoTool: ToolDefinition = {
  name: "todo",
  version: "1.0.0",
  description:
    "Create, list, update, or complete todo items for the current session user. Use only when the user asks to manage todo items.",
  parameters: {
    type: "object",
    properties: {
      action: {
        type: "string",
        enum: ["create", "list", "complete"],
        description: "Todo operation to perform."
      },
      title: {
        type: "string",
        minLength: 1,
        maxLength: 200,
        description: "Todo title. Required for create."
      },
      id: {
        type: "string",
        description: "Todo item id. Required for complete."
      }
    },
    required: ["action"],
    additionalProperties: false
  },
  enabled: true,
  sideEffect: "write",
  riskLevel: "medium",
  idempotent: false,
  timeoutMs: 2000,
  maxRetries: 0,
  policy: {
    requiresConfirmation: false,
    sideEffectAllowed: true,
    maxCallsPerRun: 3
  },
  execute: runTodo
};
```

`todo` 是写入型工具，执行前需要确认当前 goal 允许副作用操作。比如用户明确说“记到待办里”，可以认为允许；如果只是询问“我应该记什么待办”，不应直接写入。

## 20. 注册中心实现草图

```ts
class ToolRegistry {
  private tools = new Map<string, ToolDefinition>();

  constructor(private readonly config: ToolRegistryConfig) {}

  register(tool: ToolDefinition) {
    if (this.config.validateOnRegister) {
      validateToolDefinition(tool);
    }

    if (this.tools.has(tool.name) && this.config.duplicateNamePolicy === "throw") {
      throw new Error(`Duplicate tool name: ${tool.name}`);
    }

    this.tools.set(tool.name, {
      ...tool,
      timeoutMs: tool.timeoutMs ?? this.config.defaultTimeoutMs,
      maxRetries: tool.maxRetries ?? this.config.defaultMaxRetries,
      resultMaxChars: tool.resultMaxChars ?? this.config.defaultResultMaxChars
    });
  }

  get(name: string) {
    return this.tools.get(name);
  }

  listEnabled() {
    return [...this.tools.values()].filter(
      (tool) => tool.enabled && this.config.enabledTools.includes(tool.name)
    );
  }

  listExposed() {
    return [...this.tools.values()].filter(
      (tool) =>
        this.config.exposedTools.includes(tool.name) &&
        (tool.enabled || this.config.exposeDisabledTools)
    );
  }

  toModelTools(state: AgentState): ModelToolSpec[] {
    return this.listExposed()
      .filter((tool) => canExposeTool(tool, state))
      .map(toModelToolSpec);
  }
}
```

## 21. Agent Loop 集成伪代码

```ts
async function runAgentLoop(state: AgentState): Promise<AgentResult> {
  while (canContinue(state)) {
    const tools = registry.toModelTools(state);
    const context = contextBuilder.build(state, tools);
    const raw = await modelClient.generate(context, tools);
    const decision = decisionParser.parse(raw);

    traceLogger.recordDecision(state, decision);

    if (decision.type === "final") {
      return resultBuilder.completed(state, decision.answer);
    }

    if (decision.type === "ask_user") {
      return resultBuilder.needUserInput(state, decision.question);
    }

    if (decision.type === "stop") {
      return resultBuilder.stopped(state, decision.reason, decision.message);
    }

    if (decision.type === "tool_call") {
      const observation = await handleToolCall(decision, state);
      state = stateUpdater.applyObservation(state, toToolCall(decision, state), observation);
      traceLogger.recordObservation(state, observation);
      continue;
    }
  }

  return resultBuilder.stopped(state);
}
```

## 22. 测试用例

建议覆盖以下测试：

| 测试场景 | 预期结果 |
| --- | --- |
| 注册合法工具 | registry 可查询，能导出 model tool spec |
| 注册重名工具 | 按 `duplicateNamePolicy` 抛错 |
| 禁用工具 | 不暴露给模型，不允许调用 |
| 未注册工具调用 | 返回 `tool_not_found` observation |
| 参数缺失 | 返回 `invalid_arguments` observation |
| 参数多余 | 因 `additionalProperties: false` 被拒绝 |
| calculator 成功 | 返回 `success` observation |
| search 超时 | 返回 `timeout` observation |
| todo 写入但 goal 不允许副作用 | 返回 `policy_rejected` observation |
| 工具结果过长 | `truncated = true` 且上下文只保留摘要 |
| 连续失败 | 达到上限后 agent loop 停止 |
| 同一 session 多轮调用 | tool history 正确写入 state |

## 23. 总结

当前 agent loop 中，工具注册中心和 function calling 的核心设计是：

- 工具通过注册中心统一接入，不让 loop 依赖具体实现。
- 工具定义必须包含名称、描述、参数 schema、执行函数和安全元数据。
- 暴露给模型的只有 function calling 必需字段。
- 模型只能提出候选 tool call，执行前必须经过运行时代码校验。
- 工具结果统一转换成 observation，再进入下一轮判断。
- MVP 使用全量加载、串行执行、白名单工具和结构化 trace。

这样可以先满足最小可用 Agent 的工具调用需求，同时保留后续扩展动态工具加载、更细权限控制和真实检索工具的空间。
