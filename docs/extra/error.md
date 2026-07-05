# Agent Runtime 全局错误处理设计

本文档定义当前 Agent 系统的全局错误处理方案。目标是让输入、session、context、provider、parser、judgement、policy、tool、result、trace、storage 和 WebUI 都使用同一套错误结构、错误码、恢复策略和对外展示规则。

一句话概括：

```text
错误处理不是把异常打印出来，而是把每个失败变成可分类、可恢复、可追踪、可测试、不会误报完成的运行时事实。
```

## 1. 设计目标

全局错误处理需要满足：

- 所有模块返回统一错误结构。
- 错误码稳定，能被测试、日志、trace、WebUI 和告警引用。
- 区分可恢复错误和不可恢复错误。
- 区分用户输入问题、运行时限制、外部依赖失败、内部 bug 和安全拦截。
- 可恢复错误可以进入下一轮 context，帮助模型修正。
- 不可恢复错误必须停止，不能继续伪装成完成。
- Result 必须明确返回 `need_user_input`、`stopped` 或 `failed`。
- Trace 和 logs 记录脱敏后的错误摘要。
- 不泄露 API key、system prompt、chain-of-thought、完整异常堆栈和其他 session 内容。

## 2. 核心原则

- Runtime 捕获所有边界异常，不让原始异常穿透到用户。
- LLM 只能看到必要的错误摘要，不能看到完整堆栈和敏感字段。
- 工具错误优先转换为 `ToolObservation`，由下一轮 judgement 决定是否继续。
- 结构化输出解析失败可以有限 repair，超过次数后失败。
- 预算、权限、安全类错误由代码强制处理，不交给模型决定。
- `completed` 只能在目标确实完成时返回。
- 同一错误连续出现达到阈值后必须停止。
- 所有错误必须能关联 `runId`、`sessionId`、`step` 和 `traceId`。

## 3. 统一错误结构

推荐所有模块内部使用统一的 `AgentError`。

```ts
type AgentErrorSource =
  | "input"
  | "session"
  | "context"
  | "provider"
  | "parser"
  | "judgement"
  | "policy"
  | "tool"
  | "result"
  | "storage"
  | "trace"
  | "runtime"
  | "webui";

type AgentErrorSeverity = "info" | "warn" | "error" | "fatal";

type AgentError = {
  source: AgentErrorSource;
  code: string;
  message: string;
  userMessage?: string;
  severity: AgentErrorSeverity;
  recoverable: boolean;
  retryable: boolean;
  stopReason?: StopReason;
  statusCode?: string;
  details?: Record<string, unknown>;
  cause?: unknown;
  runId?: string;
  traceId?: string;
  userId?: string;
  sessionId?: string;
  turnId?: string;
  step?: number;
  toolName?: string;
  createdAt: string;
};
```

字段说明：

| 字段 | 说明 |
| --- | --- |
| `source` | 错误来源模块 |
| `code` | 稳定错误码，用于分支、测试、日志和 UI |
| `message` | 给开发者看的短错误摘要 |
| `userMessage` | 给用户看的安全表述 |
| `severity` | 日志等级和告警级别 |
| `recoverable` | 是否可以通过下一轮 judgement 或用户补充恢复 |
| `retryable` | 是否适合由代码自动重试 |
| `stopReason` | 如果该错误导致 run 结束，对应 Result 的停止原因 |
| `statusCode` | 对应 logs 的状态码，例如 `M408`、`T500` |
| `details` | 脱敏后的结构化上下文 |
| `cause` | 原始异常，仅内部使用，默认不写入 trace |

注意：

- `message` 不应包含密钥、完整用户隐私和内部 prompt。
- `cause` 不应直接序列化到日志、trace 或 API 响应。
- `userMessage` 应保守、简短，避免把内部实现暴露给用户。

## 4. 错误码命名

错误码使用：

```text
<source>.<stable_reason>
```

示例：

```text
input.empty_message
provider.timeout
parser.invalid_json
tool.invalid_arguments
policy.side_effect_not_allowed
runtime.max_steps_exceeded
storage.sqlite_busy
```

要求：

- 小写英文。
- 使用点号分组。
- 不包含动态内容。
- 不包含 provider HTTP 原始文本。
- 不包含工具参数或用户输入。

## 5. 错误分类

### 5.1 Input 错误

| 错误码 | 含义 | recoverable | Result |
| --- | --- | --- | --- |
| `input.empty_message` | 用户消息为空 | 是 | `failed` 或 `need_user_input` |
| `input.message_too_long` | 输入超过限制 | 是 | `need_user_input` |
| `input.missing_user_id` | 缺少用户身份 | 否 | `failed` |
| `input.missing_session_id` | 缺少 session | 视产品策略 | `failed` 或创建新 session |
| `input.invalid_format` | 输入结构非法 | 是 | `failed` |
| `input.unsupported_attachment` | 附件类型不支持 | 是 | `need_user_input` |

处理原则：

- 输入错误发生在 loop 前，通常不进入 LLM。
- 可由用户修正的错误优先返回 `need_user_input`。
- 身份、session 权限类错误不能让模型尝试修复。

### 5.2 Session / Storage 错误

| 错误码 | 含义 | recoverable | Result |
| --- | --- | --- | --- |
| `session.not_found` | session 不存在 | 是 | 创建新 session 或 `failed` |
| `session.access_denied` | 访问其他用户 session | 否 | `failed` |
| `session.concurrent_run` | 同一 session 已有运行中 run | 是 | `stopped` 或排队 |
| `storage.sqlite_busy` | SQLite 写锁繁忙 | 是 | retry |
| `storage.write_failed` | 持久化写入失败 | 否或视情况 | `failed` |
| `storage.read_failed` | 持久化读取失败 | 否或视情况 | `failed` |
| `storage.corrupt_state` | 状态数据损坏 | 否 | `failed` |

处理原则：

- session 隔离错误属于安全边界，不可恢复。
- SQLite busy 可以短重试，但不要在长事务里等待工具执行。
- 持久化失败不能返回 `completed`，因为状态不可审计。

### 5.3 Context 错误

| 错误码 | 含义 | recoverable | Result |
| --- | --- | --- | --- |
| `context.too_large` | context 超出预算 | 是 | 压缩后继续 |
| `context.compression_failed` | 压缩失败 | 否或视情况 | `stopped` / `failed` |
| `context.missing_goal` | 缺少目标 | 是 | `need_user_input` |
| `context.invalid_state` | state 不一致 | 否 | `failed` |
| `context.secret_leak_blocked` | 检测到敏感字段将进入 LLM | 否 | `stopped` |

处理原则：

- context 过长先尝试压缩或裁剪。
- 压缩后仍超限，返回 `stopped/context_limit_exceeded`。
- 敏感信息不能为了完成任务而继续发送给模型。

### 5.4 Provider / Model 错误

| 错误码 | 含义 | retryable | Result |
| --- | --- | --- | --- |
| `provider.missing_api_key` | 缺少 API key | 否 | `failed` |
| `provider.invalid_api_key` | 认证失败 | 否 | `failed` |
| `provider.rate_limited` | 限流 | 是 | retry 后失败 |
| `provider.timeout` | 模型调用超时 | 是 | retry 后失败 |
| `provider.unavailable` | provider 5xx 或网络不可用 | 是 | retry 后失败 |
| `provider.context_length_exceeded` | 上下文过长 | 是 | 压缩后重试 |
| `provider.unsupported_capability` | 模型不支持工具或 JSON | 否或可降级 | `failed` / fallback |
| `provider.malformed_response` | 响应结构异常 | 是 | retry 或 parser repair |
| `provider.content_filtered` | 内容被安全过滤 | 否 | `stopped` |
| `provider.finish_length` | 输出被截断 | 是 | retry 或 `failed` |

处理原则：

- 只重试网络、超时、限流、5xx 和可恢复 malformed response。
- 不重试认证错误、缺少 key、权限错误。
- `finishReason = length` 不能直接当作完整 judgement。
- provider 错误必须转换为统一 `AgentError`，不能把 HTTP body 原样抛给上层。

### 5.5 Parser / Judgement 错误

| 错误码 | 含义 | recoverable | Result |
| --- | --- | --- | --- |
| `parser.invalid_json` | 模型输出不是合法 JSON | 是 | repair 后继续 |
| `parser.schema_mismatch` | 输出不符合 action schema | 是 | repair 后继续 |
| `parser.unknown_action` | action 类型未知 | 是 | repair 或 failed |
| `parser.empty_answer` | final answer 为空 | 是 | repair 或 failed |
| `parser.invalid_tool_arguments` | tool arguments 非 object 或非法 JSON | 是 | observation 或 repair |
| `judgement.unsupported_action` | 当前配置不允许该 action | 否 | `stopped` |
| `judgement.low_confidence_final` | final 置信不足 | 是 | 继续 loop 或 ask_user |

处理原则：

- parser repair 次数受 `parser.max_repair_attempts` 控制。
- repair 失败后返回 `failed/invalid_model_output`。
- 工具参数非法可以作为 rejected observation 返回模型修正，但连续失败要停止。

### 5.6 Policy 错误

| 错误码 | 含义 | recoverable | Result |
| --- | --- | --- | --- |
| `policy.tool_not_enabled` | 工具未启用 | 否 | observation 或 `stopped` |
| `policy.side_effect_not_allowed` | goal 不允许副作用 | 是 | `need_user_input` 或 rejected observation |
| `policy.confirmation_required` | 需要用户确认 | 是 | `need_user_input` |
| `policy.unsafe_action` | 高风险动作被拒绝 | 否 | `stopped` |
| `policy.cross_session_access` | 试图访问其他 session | 否 | `failed` |
| `policy.budget_exceeded` | 预算超限 | 否 | `stopped` |

处理原则：

- Policy 错误不应由模型绕过。
- 需要确认的动作返回 `need_user_input`，不要直接执行。
- 越权访问和高风险动作属于硬拦截。

### 5.7 Tool 错误

| 错误码 | 含义 | recoverable | retryable |
| --- | --- | --- | --- |
| `tool.not_found` | 工具不存在 | 否 | 否 |
| `tool.invalid_arguments` | 参数不符合 schema | 是 | 否 |
| `tool.policy_rejected` | 策略拒绝 | 否或需用户确认 | 否 |
| `tool.timeout` | 工具执行超时 | 视工具 | 是 |
| `tool.failed` | 工具返回失败 | 视工具 | 视工具 |
| `tool.internal_error` | 工具内部异常 | 否 | 否 |
| `tool.duplicate_call` | 重复无效调用 | 是 | 否 |
| `tool.output_too_large` | 结果过长 | 是 | 否 |

处理原则：

- 工具错误优先包装为 `ToolObservation`。
- 幂等工具且错误 retryable，可以有限重试。
- 非幂等工具默认不自动重试。
- schema、policy、budget 错误不重试。
- 工具失败不能在 final answer 中写成“已完成”。

### 5.8 Result 错误

| 错误码 | 含义 | recoverable | Result |
| --- | --- | --- | --- |
| `result.empty_answer` | final answer 为空 | 是 | `failed` 或 repair |
| `result.pending_items_unresolved` | 仍有 pending item | 是 | 继续 loop 或 `stopped` |
| `result.false_completion_claim` | 声称完成失败动作 | 否 | `failed` |
| `result.internal_trace_leak` | answer 泄露内部 trace | 否 | `failed` |
| `result.unsupported_status` | result status 非法 | 否 | `failed` |

处理原则：

- ResultBuilder 是最后防线。
- 校验失败时不能返回 `completed`。
- 如果还能继续 loop，可以返回错误 observation 或重新 judgement；否则 `failed`。

### 5.9 Trace / Logs 错误

| 错误码 | 含义 | recoverable | Result |
| --- | --- | --- | --- |
| `trace.write_failed` | trace 写入失败 | 视配置 | `failed` 或降级 |
| `trace.redaction_failed` | 脱敏失败 | 否 | `failed` |
| `logs.write_failed` | 日志写入失败 | 是 | 降级到 console |
| `logs.sink_unavailable` | 日志 sink 不可用 | 是 | 降级 |

处理原则：

- trace 是审计和测试依据，生产环境 trace 写失败应保守处理。
- logs 写失败不应影响核心任务，但需要降级记录。
- 脱敏失败必须停止输出敏感内容。

## 6. 错误生命周期

推荐错误流转：

```text
raw exception / invalid state
  -> normalize to AgentError
  -> sanitize details
  -> record logs
  -> record trace
  -> update state error counters
  -> decide recovery / retry / stop
  -> map to observation or AgentResult
```

伪代码：

```ts
async function handleError(error: unknown, ctx: ErrorContext): Promise<ErrorHandlingResult> {
  const agentError = normalizeError(error, ctx);
  const sanitized = sanitizeError(agentError);

  logger.log(toLogEvent(sanitized));
  traceLogger.recordError(toTraceEvent(sanitized));

  stateUpdater.recordError(ctx.state, sanitized);

  if (shouldRetry(sanitized, ctx.state, ctx.config)) {
    return { type: "retry", error: sanitized };
  }

  if (shouldExposeAsObservation(sanitized)) {
    return { type: "observation", observation: buildErrorObservation(sanitized) };
  }

  return { type: "result", result: resultBuilder.fromError(sanitized, ctx.state) };
}
```

## 7. 恢复策略

### 7.1 自动重试

适合自动重试：

- provider timeout。
- provider rate limit。
- provider 5xx。
- SQLite busy。
- 幂等工具的可恢复超时。

不适合自动重试：

- invalid api key。
- missing api key。
- schema validation failed。
- policy rejected。
- side effect 工具失败且非幂等。
- cross-session access。
- unsafe action。

推荐重试配置：

```yaml
error:
  max_retries:
    provider: 2
    storage: 2
    tool: 1
  backoff:
    initial_ms: 300
    max_ms: 3000
    multiplier: 2
    jitter: true
```

### 7.2 Parser repair

适合 repair：

- invalid JSON。
- schema 字段缺失。
- action 类型拼写错误。
- tool arguments 是字符串 JSON。

不适合 repair：

- 内容为空。
- provider 输出被截断且无足够信息。
- 模型拒答或安全过滤。
- 输出包含明显 prompt 泄露。

repair 次数由：

```yaml
parser:
  max_repair_attempts: 1
```

控制。

### 7.3 进入下一轮 Observation

适合变成 observation：

- 工具参数非法。
- 工具可恢复失败。
- 工具超时。
- 工具结果过长但可摘要。
- policy 需要用户确认。

示例：

```json
{
  "toolName": "calculator",
  "status": "failed",
  "error": {
    "code": "tool.invalid_arguments",
    "message": "Missing required field: expression",
    "recoverable": true
  },
  "outputSummary": "calculator 参数缺少 expression，可修正后重试。"
}
```

### 7.4 直接停止

必须直接停止：

- session 越权。
- unsafe action。
- API key 缺失或非法。
- 存储状态损坏。
- 连续错误超过上限。
- context 无法压缩且超限。
- Result 校验发现虚假完成。

## 8. 连续错误与停止条件

State 应记录错误计数：

```ts
type ErrorState = {
  consecutiveErrors: number;
  recentErrors: AgentError[];
  repeatedErrorKeys: Record<string, number>;
};
```

错误 key 建议：

```text
source + code + toolName + normalizedArgumentsHash
```

停止条件：

```ts
const shouldStopByError =
  state.consecutiveErrors >= config.agent.max_consecutive_errors ||
  repeatedSameErrorCount >= config.error.max_repeated_same_error;
```

推荐配置：

```yaml
agent:
  max_consecutive_errors: 3

error:
  max_repeated_same_error: 2
```

连续错误达到上限时：

```json
{
  "status": "failed",
  "stopReason": "tool_repeated_failure",
  "error": {
    "code": "runtime.repeated_error",
    "recoverable": false
  }
}
```

## 9. Result 映射

错误到 Result 的映射必须稳定。

| 错误类别 | Result status | stopReason |
| --- | --- | --- |
| 缺少用户可补充信息 | `need_user_input` | `waiting_user` |
| 用户输入非法且可修正 | `need_user_input` 或 `failed` | `invalid_input` |
| 达到 max steps | `stopped` | `max_steps_exceeded` |
| 达到 max tool calls | `stopped` | `max_tool_calls_exceeded` |
| 达到 max runtime | `stopped` | `max_runtime_exceeded` |
| context 无法压缩 | `stopped` 或 `failed` | `context_limit_exceeded` |
| 安全策略拒绝 | `stopped` | `unsafe_action` |
| 工具连续失败 | `failed` | `tool_repeated_failure` |
| provider 不可恢复失败 | `failed` | `model_error` |
| 模型输出无法解析 | `failed` | `invalid_model_output` |
| 存储失败 | `failed` | `storage_error` |
| 内部异常 | `failed` | `internal_error` |

建议扩展 `StopReason`：

```ts
type StopReason =
  | "final_answer"
  | "waiting_user"
  | "invalid_input"
  | "max_steps_exceeded"
  | "max_tool_calls_exceeded"
  | "max_runtime_exceeded"
  | "context_limit_exceeded"
  | "tool_error"
  | "tool_repeated_failure"
  | "model_error"
  | "invalid_model_output"
  | "unsafe_action"
  | "unsupported_request"
  | "storage_error"
  | "internal_error";
```

## 10. 对外 API 错误响应

API 响应不应暴露内部异常。

推荐结构：

```ts
type ErrorResponse = {
  status: "failed";
  message: string;
  stopReason: StopReason;
  traceId: string;
  error: {
    code: string;
    recoverable: boolean;
  };
};
```

示例：

```json
{
  "status": "failed",
  "message": "模型输出无法解析，任务未完成。",
  "stopReason": "invalid_model_output",
  "traceId": "trace_001",
  "error": {
    "code": "parser.invalid_json",
    "recoverable": true
  }
}
```

不返回：

- 原始 stack。
- provider raw response。
- Authorization header。
- system prompt。
- chain-of-thought。
- 其他 session ID 列表。

## 11. Trace 与 Logs

错误必须同时支持 trace 和 logs，但二者用途不同：

| 项 | Trace | Logs |
| --- | --- | --- |
| 目的 | 复盘、测试、审计 | 开发观察、排查 |
| 粒度 | step 级结构化事件 | 摘要级运行状态 |
| 保存 | trace store / DB | console / jsonl |
| 给 LLM | 默认不进入 | 永不进入 |

错误 trace 事件：

```ts
type ErrorTraceEvent = {
  type: "error";
  runId: string;
  sessionId: string;
  step?: number;
  source: AgentErrorSource;
  code: string;
  message: string;
  recoverable: boolean;
  retryable: boolean;
  stopReason?: string;
  details?: Record<string, unknown>;
  createdAt: string;
};
```

对应日志状态码建议沿用 logs 文档：

| source | statusCode |
| --- | --- |
| input | `I400` |
| context | `C206` / `C500` |
| provider | `M408` / `M429` / `M500` |
| parser | `J422` |
| policy | `P403` |
| tool | `T400` / `T403` / `T408` / `T500` |
| result | `R409` / `R500` |
| runtime | `R500` |
| logger | `L500` |

## 12. 脱敏与安全

错误处理必须先 sanitize，再写入任何外部通道。

必须脱敏：

- API key。
- Authorization。
- token。
- cookie。
- password。
- private key。
- provider raw request。
- provider raw response。
- system prompt。
- chain-of-thought。
- 其他用户或 session 的内容。

错误详情截断：

| 字段 | 最大长度 |
| --- | --- |
| `message` | 500 字符 |
| `userMessage` | 300 字符 |
| `details` 单字符串 | 500 字符 |
| tool result summary | 1000 字符 |
| stack | 默认不记录 |

如果脱敏失败：

```text
不要输出原始错误，返回 trace.redaction_failed，并停止外部输出。
```

## 13. 配置项

建议增加错误处理配置：

```yaml
error:
  expose_internal_message: false
  include_stack: false
  max_recent_errors: 10
  max_repeated_same_error: 2
  retry:
    provider:
      max_retries: 2
      initial_backoff_ms: 300
      max_backoff_ms: 3000
      jitter: true
    tool:
      max_retries: 1
      retry_non_idempotent: false
    storage:
      max_retries: 2
      busy_timeout_ms: 5000
  redaction:
    enabled: true
    max_string_length: 500
    include_stack: false
  behavior:
    stop_on_storage_error: true
    stop_on_trace_error: true
    stop_on_tool_error: false
```

与已有配置关系：

- `agent.max_consecutive_errors` 控制连续错误停止。
- `agent.stop_on_tool_error` 控制工具失败是否直接停止。
- `llm.max_retries` 控制 provider 重试。
- `tools.max_retries` 控制工具默认重试。
- `parser.max_repair_attempts` 控制结构化输出修复。
- `trace.redact_secrets` 控制 trace 脱敏。

## 14. 模块接入规范

### 14.1 Provider

Provider 必须：

- 捕获 HTTP、timeout、rate limit、capability 错误。
- 转换为 `AgentError(source="provider")`。
- 标记 retryable。
- 不泄露 API key 和 raw body。

### 14.2 Parser

Parser 必须：

- 返回结构化 parse result。
- 不抛出未捕获异常。
- 对 repair 次数计数。
- repair 失败后返回 `parser.*` 错误。

### 14.3 ToolExecutor

ToolExecutor 必须：

- 捕获工具内部异常。
- 转换为 `ToolObservation`。
- 按幂等性和 retryable 控制重试。
- 记录 attempts 和 duration。

### 14.4 PolicyGuard

PolicyGuard 必须：

- 使用明确错误码拒绝动作。
- 对需要确认的动作返回可恢复错误。
- 对越权和高风险动作返回不可恢复错误。

### 14.5 ResultBuilder

ResultBuilder 必须：

- 统一把最终错误映射为 `AgentResult`。
- 校验 final answer 不泄露内部信息。
- 拒绝虚假完成。
- 确保 `stopReason` 不为空。

### 14.6 WebUI

WebUI 必须：

- 只展示 `userMessage` 或 API 返回的安全 `message`。
- 显示 `traceId` 方便排查。
- 对 `recoverable = true` 的错误提供继续输入入口。
- 对 `need_user_input` 聚焦输入框。
- 不展示内部 stack 和 raw trace。

## 15. 示例

### 15.1 工具参数非法

```json
{
  "source": "tool",
  "code": "tool.invalid_arguments",
  "message": "calculator arguments failed schema validation: missing expression",
  "userMessage": "计算工具参数不完整，正在尝试修正。",
  "severity": "warn",
  "recoverable": true,
  "retryable": false,
  "statusCode": "T400",
  "toolName": "calculator"
}
```

处理：

- 生成 failed observation。
- 写入 trace。
- 进入下一轮 judgement。
- 如果重复达到阈值，返回 `failed/tool_repeated_failure`。

### 15.2 Provider 超时

```json
{
  "source": "provider",
  "code": "provider.timeout",
  "message": "model call timed out after 30000ms",
  "userMessage": "模型调用超时，任务暂时未完成。",
  "severity": "warn",
  "recoverable": true,
  "retryable": true,
  "statusCode": "M408"
}
```

处理：

- 按 `llm.max_retries` 重试。
- 重试成功后继续。
- 重试耗尽后返回 `failed/model_error`。

### 15.3 Policy 拒绝副作用

```json
{
  "source": "policy",
  "code": "policy.side_effect_not_allowed",
  "message": "todo write requested but goal.sideEffectsAllowed is false",
  "userMessage": "这个操作会写入待办，请确认是否继续。",
  "severity": "warn",
  "recoverable": true,
  "retryable": false,
  "stopReason": "waiting_user",
  "statusCode": "P403"
}
```

处理：

- 返回 `need_user_input`。
- 保存 pending confirmation。
- 用户确认后继续原 session。

### 15.4 Result 虚假完成

```json
{
  "source": "result",
  "code": "result.false_completion_claim",
  "message": "final answer claims todo created but todo observation failed",
  "userMessage": "任务没有可靠完成，待办尚未写入。",
  "severity": "error",
  "recoverable": false,
  "retryable": false,
  "stopReason": "internal_error",
  "statusCode": "R500"
}
```

处理：

- 拒绝 `completed`。
- 返回 `failed` 或 `stopped`。
- trace 记录 final answer validation failed。

## 16. 测试要求

至少覆盖：

| 测试场景 | 期望 |
| --- | --- |
| 原始异常转换 | 得到 `AgentError` |
| API key 错误 | 不重试，返回 `failed/model_error` |
| provider timeout | 按配置重试 |
| parser invalid JSON | repair 一次，失败后 `invalid_model_output` |
| 工具参数非法 | 生成 failed observation，不直接崩溃 |
| 非幂等工具失败 | 不自动重试 |
| policy 需要确认 | 返回 `need_user_input` |
| max consecutive errors | 返回 `failed/tool_repeated_failure` |
| context 超限 | 压缩，压缩失败后 `context_limit_exceeded` |
| final answer 虚假完成 | ResultBuilder 拒绝 completed |
| trace 写入错误 | 按配置停止或降级 |
| 错误脱敏 | 不包含 token、cookie、password |
| WebUI 错误响应 | 只包含安全 message、code、traceId |

## 17. MVP 落地顺序

建议按下面顺序实现：

1. 定义 `AgentError` 类型和错误码常量。
2. 实现 `normalizeError` 和 `sanitizeError`。
3. Provider 错误统一转换。
4. Parser repair 错误统一转换。
5. ToolExecutor 统一 observation 错误。
6. PolicyGuard 使用统一错误码。
7. ResultBuilder 实现错误到 Result 的映射。
8. TraceLogger 和 RuntimeLogger 接入错误事件。
9. 增加连续错误停止逻辑。
10. 增加错误处理测试 fixture。

## 18. 总结

全局错误处理的核心边界是：

```text
异常只在模块边界存在；进入 Runtime 后必须变成 AgentError、ToolObservation 或 AgentResult。
```

对当前 Agent 框架来说，最重要的不是让错误消失，而是让错误稳定地被分类、记录、恢复或停止：

- 可恢复错误帮助下一轮 judgement 修正。
- 不可恢复错误明确停止。
- 安全错误不能被模型绕过。
- 工具失败不能伪装成任务完成。
- 所有错误都能通过 traceId 复盘。
