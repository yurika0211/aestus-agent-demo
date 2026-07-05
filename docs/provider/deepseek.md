# DeepSeek Provider 接入设计

本文说明如何把 DeepSeek 作为 LLM provider 接入当前 Agent Runtime。核心原则是：DeepSeek 只作为 `ModelClient` 的一个实现，不改变 agent loop、tool registry、judgement、result builder 的主流程。

一句话概括：

```text
Agent Runtime 面向统一的 ModelClient 接口编程，DeepSeekProvider 负责把内部请求映射到 DeepSeek Chat Completions API，再把 DeepSeek 响应映射回统一的 ModelResponse。
```

## 1. 接入位置

DeepSeek 位于 agent loop 的模型调用层。

```text
AgentState
  -> ContextBuilder
  -> ToolRegistry.toModelTools()
  -> ModelClient
       -> DeepSeekProvider
  -> DecisionParser
  -> PolicyGuard
  -> ToolExecutor
  -> StateUpdater
```

DeepSeekProvider 不负责：

- 不执行工具。
- 不修改 session。
- 不直接生成最终 `AgentResult`。
- 不绕过 `DecisionParser`。
- 不保存 API key 到 trace。
- 不把 reasoning 内容直接暴露给用户。

DeepSeekProvider 只负责：

- 管理 DeepSeek API 请求参数。
- 发送模型请求。
- 处理超时、重试和 provider 错误。
- 映射 tool call、content、usage、finish reason。
- 声明当前模型能力。

## 2. Provider 配置

推荐配置：

```yaml
llm:
  provider: deepseek
  model: deepseek-chat
  temperature: 0.2
  max_output_tokens: 1024
  timeout_ms: 30000
  max_retries: 2

providers:
  deepseek:
    base_url: https://api.deepseek.com
    api_key_env: DEEPSEEK_API_KEY
    default_model: deepseek-chat
    tool_call_model: deepseek-chat
    reasoning_model: deepseek-reasoner
    stream: false
    tool_choice: auto
    response_format: auto
    redact_request_body: false
    redact_response_body: false
```

参数说明：

| 参数 | 推荐值 | 说明 |
| --- | --- | --- |
| `llm.provider` | `deepseek` | 启用 DeepSeek provider |
| `llm.model` | `deepseek-chat` | 默认模型 |
| `providers.deepseek.base_url` | `https://api.deepseek.com` | DeepSeek API 地址 |
| `providers.deepseek.api_key_env` | `DEEPSEEK_API_KEY` | API key 环境变量名 |
| `providers.deepseek.default_model` | `deepseek-chat` | 默认聊天模型 |
| `providers.deepseek.tool_call_model` | `deepseek-chat` | 需要 function calling 时使用的模型 |
| `providers.deepseek.reasoning_model` | `deepseek-reasoner` | 可选推理模型 |
| `providers.deepseek.stream` | `false` | MVP 不启用流式输出 |
| `providers.deepseek.tool_choice` | `auto` | 允许模型自行选择是否调用工具 |
| `providers.deepseek.response_format` | `auto` | 根据模型能力决定是否启用 JSON 输出 |
| `providers.deepseek.redact_request_body` | `false` | 是否在 trace 中脱敏请求体 |
| `providers.deepseek.redact_response_body` | `false` | 是否在 trace 中脱敏响应体 |

API key 只从环境变量读取：

```powershell
$env:DEEPSEEK_API_KEY = "..."
```

不要把 key 写入配置文件、trace、测试 fixture 或错误消息。

## 3. 模型选择

当前 Agent Runtime 需要稳定的结构化 judgement 和工具调用，因此默认使用 `deepseek-chat`。

| 模型 | 推荐用途 | 是否作为默认 agent loop 模型 |
| --- | --- | --- |
| `deepseek-chat` | 普通对话、结构化输出、工具调用决策 | 是 |
| `deepseek-reasoner` | 复杂推理、方案分析、无工具的直接回答 | 否 |

建议：

- MVP 阶段使用 `deepseek-chat` 跑完整 agent loop。
- 不要默认用 `deepseek-reasoner` 做 function calling。
- 如果引入 `deepseek-reasoner`，应作为可选 planner 或 final answer model，并由 capability 检查决定是否允许工具调用。

原因：

- agent loop 的稳定性依赖结构化 action。
- 工具调用需要模型输出可解析的 `tool_call`。
- reasoner 模型可能返回 reasoning 内容，运行时必须避免把内部推理直接展示给用户。

## 4. Provider 能力声明

不要在 agent loop 里硬编码“DeepSeek 支持什么”。DeepSeekProvider 应声明能力，运行时按能力选择调用策略。

```ts
type ProviderCapabilities = {
  supportsTools: boolean;
  supportsToolChoice: boolean;
  supportsJsonMode: boolean;
  supportsStreaming: boolean;
  supportsReasoningContent: boolean;
  supportsUsage: boolean;
};
```

推荐能力配置：

```ts
const deepSeekChatCapabilities: ProviderCapabilities = {
  supportsTools: true,
  supportsToolChoice: true,
  supportsJsonMode: true,
  supportsStreaming: true,
  supportsReasoningContent: false,
  supportsUsage: true
};

const deepSeekReasonerCapabilities: ProviderCapabilities = {
  supportsTools: false,
  supportsToolChoice: false,
  supportsJsonMode: false,
  supportsStreaming: true,
  supportsReasoningContent: true,
  supportsUsage: true
};
```

模型能力变化时，只改 provider adapter，不改 agent loop 主逻辑。

## 5. 统一 ModelClient 接口

Agent Runtime 不直接依赖 DeepSeek SDK 或 HTTP 细节，而是依赖统一接口。

```ts
type ModelClient = {
  providerName: string;
  capabilities: ProviderCapabilities;
  generate(request: ModelRequest): Promise<ModelResponse>;
};
```

内部请求结构：

```ts
type ModelRequest = {
  runId: string;
  messages: ModelMessage[];
  tools?: ModelToolSpec[];
  toolChoice?: "auto" | "none" | "required";
  responseFormat?: "text" | "json_object";
  temperature?: number;
  maxOutputTokens?: number;
  timeoutMs?: number;
  metadata?: Record<string, unknown>;
};
```

内部响应结构：

```ts
type ModelResponse = {
  provider: "deepseek";
  model: string;
  content: string;
  toolCalls: ModelToolCall[];
  reasoningContent?: string;
  finishReason:
    | "stop"
    | "tool_calls"
    | "length"
    | "content_filter"
    | "error";
  usage?: {
    inputTokens: number;
    outputTokens: number;
    totalTokens: number;
  };
  raw?: unknown;
};
```

`reasoningContent` 是内部字段，默认不进入 final answer，也不直接进入下一轮上下文。

## 6. 请求映射

DeepSeek API 采用 OpenAI-compatible Chat Completions 风格，Provider 可以按下面方式映射。

```ts
type DeepSeekChatRequest = {
  model: string;
  messages: Array<{
    role: "system" | "user" | "assistant" | "tool";
    content: string;
    tool_call_id?: string;
  }>;
  tools?: ModelToolSpec[];
  tool_choice?: "auto" | "none" | "required";
  response_format?: {
    type: "json_object";
  };
  temperature?: number;
  max_tokens?: number;
  stream?: boolean;
};
```

映射规则：

| 内部字段 | DeepSeek 字段 |
| --- | --- |
| `request.messages` | `messages` |
| `request.tools` | `tools` |
| `request.toolChoice` | `tool_choice` |
| `request.responseFormat = json_object` | `response_format.type = json_object` |
| `request.temperature` | `temperature` |
| `request.maxOutputTokens` | `max_tokens` |
| `config.stream` | `stream` |

请求头：

```text
Authorization: Bearer ${DEEPSEEK_API_KEY}
Content-Type: application/json
```

Provider 需要在发送前做能力检查：

```ts
if (request.tools?.length && !capabilities.supportsTools) {
  throw new ProviderCapabilityError("DeepSeek model does not support tool calling");
}

if (request.responseFormat === "json_object" && !capabilities.supportsJsonMode) {
  throw new ProviderCapabilityError("DeepSeek model does not support JSON mode");
}
```

## 7. 响应映射

DeepSeek 响应进入 Runtime 前要统一转换。

```ts
function mapDeepSeekResponse(raw: DeepSeekChatResponse): ModelResponse {
  const choice = raw.choices[0];
  const message = choice.message;

  return {
    provider: "deepseek",
    model: raw.model,
    content: message.content ?? "",
    reasoningContent: message.reasoning_content,
    toolCalls: (message.tool_calls ?? []).map((call) => ({
      id: call.id,
      name: call.function.name,
      argumentsText: call.function.arguments
    })),
    finishReason: mapFinishReason(choice.finish_reason),
    usage: raw.usage
      ? {
          inputTokens: raw.usage.prompt_tokens,
          outputTokens: raw.usage.completion_tokens,
          totalTokens: raw.usage.total_tokens
        }
      : undefined,
    raw
  };
}
```

`argumentsText` 不应直接执行，需要交给 `DecisionParser` 做 JSON parse 和 schema 校验。

finish reason 映射：

| DeepSeek finish reason | 内部 finishReason | 处理方式 |
| --- | --- | --- |
| `stop` | `stop` | 正常解析 content |
| `tool_calls` | `tool_calls` | 解析 tool calls |
| `length` | `length` | 视为输出被截断，通常需要失败或重试 |
| `content_filter` | `content_filter` | 返回安全拦截结果 |
| 其他 | `error` | 转换为 provider 错误 |

## 8. Function Calling 策略

当前 agent loop 的推荐策略是：使用 DeepSeek 原生 tool calling，失败时再走结构化 JSON fallback。

### 8.1 原生 Tool Calling

适用条件：

- 当前模型 `supportsTools = true`。
- `ToolRegistry` 导出了 `ModelToolSpec[]`。
- 当前 judgement 允许 `tool_call`。

请求示例：

```json
{
  "model": "deepseek-chat",
  "messages": [
    {
      "role": "system",
      "content": "你是一个 Agent Runtime 的决策模型。根据上下文输出 final、tool_call、ask_user 或 stop。"
    },
    {
      "role": "user",
      "content": "帮我算一下 1280 的 15% 再加 36"
    }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "calculator",
        "description": "Evaluate a deterministic arithmetic expression.",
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
    }
  ],
  "tool_choice": "auto",
  "temperature": 0.2,
  "max_tokens": 1024
}
```

响应中如果出现 `tool_calls`，Provider 只做协议转换，真正能否执行由 `DecisionParser + PolicyGuard + ToolExecutor` 决定。

### 8.2 JSON Action Fallback

当模型不支持原生 tools，或 provider 配置关闭 tools 时，可以使用 JSON action 模式。

此时 prompt 明确要求模型输出：

```json
{
  "type": "tool_call",
  "tool": "calculator",
  "arguments": {
    "expression": "(1280 * 0.15) + 36",
    "precision": 2
  },
  "reason": "用户要求精确计算"
}
```

要求：

- `response_format` 可用时使用 `json_object`。
- `response_format` 不可用时仍要求 JSON，但解析失败要进入 repair 或 failed。
- JSON fallback 仍然必须经过工具注册中心和 schema 校验。

### 8.3 Reasoner 模型策略

`deepseek-reasoner` 不作为 MVP 的工具调用模型。

可选使用方式：

- 用于无工具的复杂解释型回答。
- 用于生成计划摘要，再交给 `deepseek-chat` 做实际 tool calling。
- 用于 final answer 润色，但只能基于已确认 observation。

限制：

- 不直接暴露 reasoning content。
- 不把完整 reasoning content 长期塞回 context。
- 如果需要工具调用，切回 `tool_call_model`。

## 9. DecisionParser 对接

Provider 输出的 `ModelResponse` 进入 `DecisionParser`。

解析规则：

```ts
function parseModelResponse(response: ModelResponse): AgentDecision {
  if (response.toolCalls.length > 0) {
    const first = response.toolCalls[0];
    return {
      type: "tool_call",
      tool_call_id: first.id,
      tool: first.name,
      arguments: parseJsonObject(first.argumentsText)
    };
  }

  return parseJsonActionOrFinal(response.content);
}
```

MVP 先只执行一个 tool call：

- 如果模型返回多个 tool calls，只取第一个，或由 parser 返回 `multiple_tool_calls_not_supported`。
- 不支持并行执行。
- 每次 tool observation 回写 state 后，再进入下一轮模型判断。
- Provider adapter 只做协议映射，Runtime 内部统一使用扁平 `tool_call` 结构：`tool_call_id`、`tool`、`arguments`。

## 10. 多轮 Tool Message 映射

工具执行后，下一轮请求需要把 observation 以 `tool` message 形式或摘要文本形式传回模型。

推荐内部结构：

```ts
type ModelMessage =
  | { role: "system"; content: string }
  | { role: "user"; content: string }
  | { role: "assistant"; content: string; toolCalls?: ModelToolCall[] }
  | { role: "tool"; content: string; toolCallId: string };
```

DeepSeek 请求映射：

```json
{
  "role": "tool",
  "tool_call_id": "call_001",
  "content": "{\"status\":\"success\",\"summary\":\"计算结果为 228\",\"data\":{\"result\":228}}"
}
```

注意：

- `tool` message 内容应使用 observation 摘要和关键结构化字段。
- 不要把完整 trace、内部异常堆栈或敏感数据传给模型。
- 如果 provider 对 tool message 兼容性不足，可以退化成普通 assistant/user 上下文摘要。

## 11. 错误处理

Provider 错误应转换为统一错误码。

```ts
type ProviderError = {
  source: "provider";
  provider: "deepseek";
  code:
    | "missing_api_key"
    | "invalid_api_key"
    | "rate_limited"
    | "timeout"
    | "provider_unavailable"
    | "context_length_exceeded"
    | "unsupported_capability"
    | "malformed_response"
    | "content_filtered"
    | "internal_error";
  message: string;
  recoverable: boolean;
};
```

错误映射：

| 场景 | 错误码 | 是否可恢复 |
| --- | --- | --- |
| 未配置 API key | `missing_api_key` | 否 |
| 认证失败 | `invalid_api_key` | 否 |
| HTTP 429 | `rate_limited` | 是 |
| 请求超时 | `timeout` | 是 |
| HTTP 5xx | `provider_unavailable` | 是 |
| 上下文过长 | `context_length_exceeded` | 是 |
| 模型不支持工具 | `unsupported_capability` | 否或降级 |
| 响应结构异常 | `malformed_response` | 是 |
| 内容安全拦截 | `content_filtered` | 否 |

重试策略：

- 只重试网络错误、超时、429、5xx、可恢复 malformed response。
- 不重试认证错误、缺少 key、权限错误、unsupported capability。
- 使用指数退避。
- 重试次数受 `llm.max_retries` 控制。

## 12. 预算与 Usage

DeepSeek 返回 usage 时，应写入 AgentState 的预算统计。

```ts
type ModelUsage = {
  inputTokens: number;
  outputTokens: number;
  totalTokens: number;
};
```

使用方式：

- 更新 `state.budgets.tokenUsed`。
- trace 记录每轮 token 用量。
- 如果 `finishReason = length`，说明输出被截断，不应直接当完整 judgement。
- 当接近 `context.max_tokens` 时，触发 context 压缩。

## 13. Trace 设计

Provider trace 只记录排查必要信息。

```ts
type ProviderTraceEvent = {
  type: "model_call_completed";
  runId: string;
  provider: "deepseek";
  model: string;
  durationMs: number;
  finishReason: string;
  inputTokens?: number;
  outputTokens?: number;
  toolCallCount: number;
  errorCode?: string;
};
```

不要默认记录：

- API key。
- Authorization header。
- 完整 system prompt。
- 完整 reasoning content。
- 用户隐私原文。
- 完整工具结果。

可以按本地调试配置记录完整 raw response，但必须默认关闭，并做脱敏。

## 14. 安全边界

DeepSeekProvider 不负责安全决策，但必须支持安全边界落地。

必须做到：

- API key 只从环境变量读取。
- 请求和响应日志默认脱敏。
- 不暴露 reasoning content。
- 不让模型直接决定是否执行工具。
- 不让 provider 跳过 `PolicyGuard`。
- 不把 DeepSeek 返回的 tool arguments 直接执行。

Prompt injection 防护仍由整体 agent runtime 完成：

- system prompt 声明工具调用规则。
- ToolRegistry 限制工具白名单。
- DecisionParser 校验结构。
- PolicyGuard 校验权限和副作用。
- ToolExecutor 校验 schema 和执行边界。

## 15. 最小实现步骤

MVP 可以按下面顺序实现：

1. 增加 `DeepSeekProviderConfig`。
2. 实现 `DeepSeekProvider implements ModelClient`。
3. 支持非流式 `/chat/completions` 调用。
4. 支持 `deepseek-chat` 普通文本响应。
5. 支持 tool calling 请求和响应映射。
6. 支持 usage 和 finish reason 映射。
7. 支持 provider 错误码和重试。
8. 接入 `ModelClientFactory`，通过 `llm.provider = deepseek` 选择。
9. 增加 mock DeepSeek 响应用于测试。
10. 默认关闭 streaming 和 reasoner 特殊链路。

## 16. 实现草图

```ts
type DeepSeekProviderConfig = {
  baseUrl: string;
  apiKeyEnv: string;
  model: string;
  timeoutMs: number;
  maxRetries: number;
  stream: boolean;
};

class DeepSeekProvider implements ModelClient {
  providerName = "deepseek";

  constructor(private readonly config: DeepSeekProviderConfig) {}

  get capabilities(): ProviderCapabilities {
    return getDeepSeekCapabilities(this.config.model);
  }

  async generate(request: ModelRequest): Promise<ModelResponse> {
    this.assertCapabilities(request);

    const payload = this.toDeepSeekRequest(request);
    const raw = await this.postChatCompletions(payload);

    return mapDeepSeekResponse(raw);
  }

  private assertCapabilities(request: ModelRequest) {
    if (request.tools?.length && !this.capabilities.supportsTools) {
      throw providerError("unsupported_capability", "Current DeepSeek model does not support tools");
    }
  }

  private toDeepSeekRequest(request: ModelRequest): DeepSeekChatRequest {
    return {
      model: this.config.model,
      messages: request.messages.map(mapMessage),
      tools: request.tools,
      tool_choice: request.toolChoice ?? "auto",
      response_format:
        request.responseFormat === "json_object"
          ? { type: "json_object" }
          : undefined,
      temperature: request.temperature,
      max_tokens: request.maxOutputTokens,
      stream: this.config.stream
    };
  }
}
```

Provider 工厂：

```ts
function createModelClient(config: RuntimeConfig): ModelClient {
  if (config.llm.provider === "deepseek") {
    return new DeepSeekProvider({
      baseUrl: config.providers.deepseek.base_url,
      apiKeyEnv: config.providers.deepseek.api_key_env,
      model: config.llm.model || config.providers.deepseek.default_model,
      timeoutMs: config.llm.timeout_ms,
      maxRetries: config.llm.max_retries,
      stream: config.providers.deepseek.stream
    });
  }

  throw new Error(`Unsupported provider: ${config.llm.provider}`);
}
```

## 17. 测试用例

建议覆盖：

| 测试场景 | 预期结果 |
| --- | --- |
| `llm.provider = deepseek` | `ModelClientFactory` 返回 `DeepSeekProvider` |
| 未设置 `DEEPSEEK_API_KEY` | 返回 `missing_api_key` |
| 普通文本响应 | 映射为 `ModelResponse.content` |
| 原生 tool call 响应 | 映射为 `ModelResponse.toolCalls` |
| tool arguments 非法 JSON | `DecisionParser` 返回解析错误 |
| `deepseek-reasoner` 携带 tools | 返回 `unsupported_capability` 或切换 tool model |
| response `finish_reason = length` | 不直接 final，返回截断错误 |
| HTTP 429 | 按配置重试 |
| HTTP 401 | 不重试，返回 `invalid_api_key` |
| usage 存在 | 写入 token usage |
| reasoning content 存在 | 不进入 final answer |
| trace 开启 | 不记录 API key 和完整 Authorization header |

## 18. 推荐默认策略

对当前 agent 框架，推荐默认策略如下：

```yaml
llm:
  provider: deepseek
  model: deepseek-chat
  temperature: 0.2
  max_output_tokens: 1024
  timeout_ms: 30000
  max_retries: 2

providers:
  deepseek:
    base_url: https://api.deepseek.com
    api_key_env: DEEPSEEK_API_KEY
    default_model: deepseek-chat
    tool_call_model: deepseek-chat
    reasoning_model: deepseek-reasoner
    stream: false
    tool_choice: auto
    response_format: auto
```

运行策略：

- agent loop 默认使用 `deepseek-chat`。
- 工具调用默认走原生 function calling。
- 如果原生 function calling 不可用，使用 JSON action fallback。
- reasoner 模型只作为后续增强，不进入 MVP 主链路。
- 所有 tool call 必须经过当前工具注册中心和 policy guard。

## 19. 总结

DeepSeek 接入当前 Agent Runtime 时，最重要的是保持边界清晰：

- DeepSeekProvider 只处理模型协议，不处理工具执行。
- Agent loop 继续依赖统一的 `ModelClient`。
- 工具能力通过 `ToolRegistry` 暴露给模型。
- 模型返回的 tool call 只是候选动作，必须由 runtime 校验。
- `deepseek-chat` 作为默认工具调用模型。
- `deepseek-reasoner` 作为可选增强，不默认进入 function calling 主链路。
- API key、reasoning content 和 raw response 都要有明确的 trace 脱敏策略。

这样可以用较小改动把 DeepSeek 接入现有设计，同时保留后续多 provider、模型路由和复杂推理链路的扩展空间。
