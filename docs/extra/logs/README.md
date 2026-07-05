# Runtime Logs 设计方案

本文说明 Agent Runtime 运行时的基础日志方案。目标是在代码运行过程中清晰展示关键状态、状态码、颜色提醒和脱敏后的上下文摘要，方便本地开发、调试和问题定位。

一句话概括：

```text
Runtime logs 面向运行时可读性，Trace 面向复盘和审计；日志可以展示状态进度，但不能泄露密钥、完整 prompt、完整工具输出或用户隐私。
```

## 1. 设计目标

日志系统需要满足：

- 运行时能看到基础进度。
- 每条日志带稳定状态码。
- 控制台使用不同颜色区分状态。
- 日志字段结构化，便于后续写入文件或查询。
- 私密信息默认脱敏。
- 长文本默认截断。
- 关键事件能关联 `runId`、`sessionId`、`step` 和 `traceId`。
- 不把日志直接塞进 LLM context。

日志系统不负责：

- 不替代 trace store。
- 不决定 agent loop 状态转移。
- 不暴露 chain-of-thought。
- 不保存完整 provider request / response。
- 不绕过工具和 provider 自身的脱敏策略。

## 2. Logs 与 Trace 的关系

| 项 | Runtime Logs | Trace |
| --- | --- | --- |
| 主要用途 | 开发时观察运行状态 | 复盘、审计、测试断言 |
| 展示方式 | 控制台彩色输出，文件 JSON | trace store 或调试面板 |
| 粒度 | 摘要级 | 可更细，但仍需脱敏 |
| 是否给 LLM | 否 | 默认否，只能摘要后进入 context |
| 是否包含原始数据 | 默认不包含 | 调试开关下可保存脱敏摘要 |

建议：日志记录“发生了什么”，trace 记录“为什么能复盘”。

## 3. 日志等级

推荐等级：

| 等级 | 使用场景 | 控制台颜色 |
| --- | --- | --- |
| `debug` | 本地调试细节，例如 context 压缩、schema 校验摘要 | 灰色 |
| `info` | 常规流程，例如 input received、model call started | 蓝色 |
| `success` | 成功完成的关键动作，例如 tool success、result completed | 绿色 |
| `warn` | 可恢复异常或降级，例如 parser repair、retry、truncated | 黄色 |
| `error` | 当前 run 失败或某一步不可执行 | 红色 |
| `fatal` | Runtime 无法继续工作，例如配置缺失、启动失败 | 紫红色 |

控制台颜色只用于人类阅读。写入文件时不要保留 ANSI 颜色码。

## 4. 状态码设计

状态码使用稳定字符串，方便检索和测试断言。

格式：

```text
<domain><http-like-code>
```

domain 前缀：

| 前缀 | 领域 |
| --- | --- |
| `I` | input |
| `S` | session/state |
| `C` | context |
| `M` | model/provider |
| `J` | judgement/parser |
| `T` | tool |
| `P` | policy |
| `R` | result |
| `L` | logger/runtime |

状态码建议：

| 状态码 | 等级 | 含义 |
| --- | --- | --- |
| `I100` | `info` | 收到用户输入 |
| `I400` | `error` | 用户输入非法 |
| `S100` | `info` | session 已加载 |
| `S404` | `warn` | session 不存在，创建新 session |
| `C100` | `info` | context 构建开始 |
| `C206` | `warn` | context 被压缩或截断 |
| `M100` | `info` | 模型调用开始 |
| `M200` | `success` | 模型调用成功 |
| `M408` | `warn` | 模型调用超时，准备重试 |
| `M429` | `warn` | provider 限流 |
| `M500` | `error` | provider 调用失败 |
| `J100` | `info` | judgement 解析开始 |
| `J200` | `success` | judgement 解析成功 |
| `J422` | `warn` | 模型输出结构不合法，尝试修复 |
| `T100` | `info` | 工具调用开始 |
| `T200` | `success` | 工具调用成功 |
| `T400` | `warn` | 工具参数不合法 |
| `T403` | `warn` | 工具调用被策略拒绝 |
| `T408` | `warn` | 工具执行超时 |
| `T500` | `error` | 工具内部失败 |
| `P403` | `warn` | policy guard 拒绝动作 |
| `R200` | `success` | run completed |
| `R202` | `info` | 等待用户补充输入 |
| `R409` | `warn` | run stopped by budget |
| `R500` | `error` | run failed |
| `L500` | `fatal` | logger 初始化失败 |

状态码不等同 HTTP 状态码，但使用类似语义：

- `1xx`: 开始或处理中。
- `2xx`: 成功或已接受。
- `4xx`: 输入、策略、预算或可恢复问题。
- `5xx`: provider、tool、runtime 内部失败。

## 5. 日志事件结构

日志内部统一使用结构化事件。

```ts
type LogLevel = "debug" | "info" | "success" | "warn" | "error" | "fatal";

type RuntimeLogEvent = {
  timestamp: string;
  level: LogLevel;
  statusCode: string;
  message: string;
  runId?: string;
  traceId?: string;
  userId?: string;
  sessionId?: string;
  turnId?: string;
  step?: number;
  component:
    | "input"
    | "session"
    | "context"
    | "model"
    | "parser"
    | "policy"
    | "tool"
    | "result"
    | "runtime";
  durationMs?: number;
  data?: Record<string, unknown>;
};
```

字段要求：

| 字段 | 要求 |
| --- | --- |
| `timestamp` | ISO 时间字符串 |
| `level` | 必填 |
| `statusCode` | 必填，使用稳定状态码 |
| `message` | 必填，短文本摘要 |
| `component` | 必填，用于过滤 |
| `runId` | 有 run 后必填 |
| `sessionId` | session 相关事件必填 |
| `step` | agent loop 内事件必填 |
| `data` | 只放脱敏后的摘要字段 |

## 6. 控制台输出格式

控制台输出应短、可扫读。

推荐格式：

```text
[21:52:03.128] INFO    I100 input   run=run_001 session=s_001 step=0 received user input
[21:52:03.342] INFO    M100 model   run=run_001 step=1 provider=deepseek model=deepseek-chat call started
[21:52:04.221] SUCCESS M200 model   run=run_001 step=1 duration=879ms finish=tool_calls tokens=812/96
[21:52:04.225] INFO    T100 tool    run=run_001 step=1 tool=calculator call started
[21:52:04.230] SUCCESS T200 tool    run=run_001 step=1 tool=calculator duration=5ms result=228
[21:52:04.611] SUCCESS R200 result  run=run_001 status=completed duration=1483ms
```

颜色映射：

```ts
const levelColors = {
  debug: "\x1b[90m",
  info: "\x1b[34m",
  success: "\x1b[32m",
  warn: "\x1b[33m",
  error: "\x1b[31m",
  fatal: "\x1b[35m"
};

const resetColor = "\x1b[0m";
```

建议支持 `NO_COLOR` 环境变量：

```text
NO_COLOR=1
```

当设置 `NO_COLOR` 时，控制台不输出 ANSI 颜色码。

## 7. 文件输出格式

文件日志推荐使用 JSON Lines，不带颜色。

示例：

```json
{"timestamp":"2026-07-05T21:52:04.221+08:00","level":"success","statusCode":"M200","component":"model","runId":"run_001","step":1,"message":"model call completed","durationMs":879,"data":{"provider":"deepseek","model":"deepseek-chat","finishReason":"tool_calls","inputTokens":812,"outputTokens":96}}
```

文件输出优点：

- 可被脚本读取。
- 方便测试断言。
- 方便后续接入日志平台。
- 避免颜色码污染。

## 8. 脱敏与截断

日志进入任何 sink 前必须先经过 sanitizer。

### 8.1 敏感字段

字段名命中以下模式时必须脱敏：

```text
api_key
apikey
authorization
access_token
refresh_token
token
secret
password
passwd
cookie
set-cookie
private_key
client_secret
```

脱敏策略：

```text
sk-1234567890abcdef -> sk-12...cdef
Bearer abcdefghijkl -> Bearer abcd...ijkl
password: hunter2 -> password: [REDACTED]
```

推荐规则：

- 密钥类字段只保留前 4 位和后 4 位。
- password、cookie 默认完全替换为 `[REDACTED]`。
- Authorization 只保留 scheme 和短 hash。
- 未知高风险字段直接 `[REDACTED]`。

### 8.2 文本截断

长文本默认截断。

推荐限制：

| 类型 | 默认最大长度 |
| --- | --- |
| 单个字符串字段 | `500` 字符 |
| 用户输入摘要 | `300` 字符 |
| tool arguments 摘要 | `500` 字符 |
| tool result 摘要 | `1000` 字符 |
| model content 摘要 | `1000` 字符 |
| error stack | 默认不记录 |

截断格式：

```text
原始内容前 500 字符... [TRUNCATED chars=1832]
```

### 8.3 结构限制

复杂对象也要限制大小。

```ts
type RedactionConfig = {
  enabled: boolean;
  maxStringLength: number;
  maxArrayItems: number;
  maxObjectDepth: number;
  keepPrefixChars: number;
  keepSuffixChars: number;
  redactedText: string;
};
```

推荐默认值：

```ts
const defaultRedactionConfig: RedactionConfig = {
  enabled: true,
  maxStringLength: 500,
  maxArrayItems: 20,
  maxObjectDepth: 4,
  keepPrefixChars: 4,
  keepSuffixChars: 4,
  redactedText: "[REDACTED]"
};
```

## 9. Logger 配置

推荐配置：

```yaml
logs:
  enabled: true
  level: info
  console:
    enabled: true
    colors: true
    timestamp: true
  file:
    enabled: true
    path: ./logs/runtime.log
    format: jsonl
  redaction:
    enabled: true
    max_string_length: 500
    max_array_items: 20
    max_object_depth: 4
    keep_prefix_chars: 4
    keep_suffix_chars: 4
  events:
    include_model_content: false
    include_tool_args: true
    include_tool_result: true
    include_stack: false
```

和现有 `trace` 配置的关系：

- `trace.enabled` 控制 trace 记录。
- `logs.enabled` 控制运行时日志展示。
- 两者可以同时开启。
- logs 默认更短，trace 可以更完整，但都必须脱敏。

## 10. Logger 接口

推荐接口：

```ts
type RuntimeLogger = {
  debug(event: Omit<RuntimeLogEvent, "level" | "timestamp">): void;
  info(event: Omit<RuntimeLogEvent, "level" | "timestamp">): void;
  success(event: Omit<RuntimeLogEvent, "level" | "timestamp">): void;
  warn(event: Omit<RuntimeLogEvent, "level" | "timestamp">): void;
  error(event: Omit<RuntimeLogEvent, "level" | "timestamp">): void;
  fatal(event: Omit<RuntimeLogEvent, "level" | "timestamp">): void;
};
```

使用示例：

```ts
logger.info({
  statusCode: "M100",
  component: "model",
  runId: state.runId,
  sessionId: state.sessionId,
  step: state.steps,
  message: "model call started",
  data: {
    provider: "deepseek",
    model: "deepseek-chat"
  }
});
```

## 11. Sanitizer 实现草图

```ts
function sanitize(value: unknown, config: RedactionConfig, depth = 0): unknown {
  if (!config.enabled) {
    return value;
  }

  if (depth > config.maxObjectDepth) {
    return "[MAX_DEPTH]";
  }

  if (typeof value === "string") {
    return truncateString(value, config.maxStringLength);
  }

  if (Array.isArray(value)) {
    return value
      .slice(0, config.maxArrayItems)
      .map((item) => sanitize(item, config, depth + 1));
  }

  if (value && typeof value === "object") {
    const result: Record<string, unknown> = {};

    for (const [key, child] of Object.entries(value)) {
      if (isSensitiveKey(key)) {
        result[key] = redactValue(String(child), config);
      } else {
        result[key] = sanitize(child, config, depth + 1);
      }
    }

    return result;
  }

  return value;
}
```

所有日志事件都必须先：

```text
RuntimeLogEvent -> sanitize -> console formatter / json file writer
```

不要允许业务代码直接写 `console.log(rawObject)`。

## 12. Agent Loop 接入点

建议在这些位置输出基础日志：

| 接入点 | 状态码 | 内容 |
| --- | --- | --- |
| 接收输入 | `I100` | userId、sessionId、输入摘要 |
| 输入非法 | `I400` | 错误原因 |
| 加载 session | `S100` / `S404` | session 状态 |
| 构建 context | `C100` | message 数、tool 数 |
| context 压缩 | `C206` | 压缩前后长度 |
| 模型调用开始 | `M100` | provider、model |
| 模型调用成功 | `M200` | finishReason、usage、耗时 |
| 模型调用失败 | `M500` | provider 错误码 |
| judgement 解析成功 | `J200` | action type |
| judgement 修复 | `J422` | parser 错误摘要 |
| policy 拒绝 | `P403` | 拒绝原因 |
| 工具调用开始 | `T100` | tool name、参数摘要 |
| 工具调用成功 | `T200` | status、结果摘要、耗时 |
| 工具调用失败 | `T500` | error code、recoverable |
| 最终完成 | `R200` | result status、总耗时 |
| 等待用户 | `R202` | missingInformation |
| 预算停止 | `R409` | stopReason |
| 运行失败 | `R500` | error code |

## 13. 示例运行日志

```text
[21:52:03.128] INFO    I100 input   run=run_001 session=s_001 step=0 text="帮我算一下 1280 的 15% 再加 36"
[21:52:03.131] INFO    S100 session run=run_001 session=s_001 turns=3 summary=true
[21:52:03.144] INFO    C100 context run=run_001 step=1 messages=6 tools=3
[21:52:03.342] INFO    M100 model   run=run_001 step=1 provider=deepseek model=deepseek-chat
[21:52:04.221] SUCCESS M200 model   run=run_001 step=1 duration=879ms finish=tool_calls tokens=812/96
[21:52:04.225] INFO    T100 tool    run=run_001 step=1 tool=calculator args="{\"expression\":\"(1280 * 0.15) + 36\",\"precision\":2}"
[21:52:04.230] SUCCESS T200 tool    run=run_001 step=1 tool=calculator duration=5ms result="228"
[21:52:04.611] SUCCESS R200 result  run=run_001 status=completed duration=1483ms
```

失败示例：

```text
[21:55:10.018] INFO    M100 model   run=run_002 step=1 provider=deepseek model=deepseek-chat
[21:55:40.030] WARN    M408 model   run=run_002 step=1 timeout=30000ms retry=1/2
[21:55:41.284] SUCCESS M200 model   run=run_002 step=1 duration=1254ms finish=stop tokens=902/121
[21:55:41.291] WARN    J422 parser  run=run_002 step=1 reason="invalid json action" repair=1/1
[21:55:41.690] ERROR   R500 result  run=run_002 status=failed error=parser_failed
```

脱敏示例：

```text
Authorization: Bearer sk-1234567890abcdef
```

输出为：

```text
Authorization: Bearer sk-1...cdef
```

## 14. 测试用例

建议覆盖：

| 测试场景 | 预期结果 |
| --- | --- |
| info 日志输出 | 包含 `level`、`statusCode`、`message` |
| error 日志输出 | 控制台使用红色 |
| 设置 `NO_COLOR=1` | 不输出 ANSI 颜色码 |
| 文件日志 | 输出 JSON Lines，不带颜色 |
| API key 字段 | 被脱敏 |
| Authorization header | 被脱敏 |
| password 字段 | 输出 `[REDACTED]` |
| 长字符串 | 被截断并带 `[TRUNCATED]` |
| 深层对象 | 超过深度后输出 `[MAX_DEPTH]` |
| 工具结果过长 | 只记录摘要 |
| 模型 raw response | 默认不记录 |
| logger disabled | 不输出日志 |

## 15. MVP 实现范围

最小版本建议先实现：

- 控制台彩色日志。
- JSON Lines 文件日志。
- 稳定状态码。
- `runId/sessionId/step/component` 基础字段。
- 敏感字段脱敏。
- 长字符串截断。
- `NO_COLOR` 支持。
- agent loop 关键节点日志。

暂不实现：

- 日志平台接入。
- WebUI 实时日志流。
- 日志采样。
- 多租户日志权限。
- 完整 raw request / response 存档。

## 16. 总结

日志方案的核心边界：

- 控制台日志展示运行状态，状态码必须稳定。
- 颜色只用于控制台，文件日志必须结构化。
- 所有日志先 sanitize，再输出。
- 密钥、token、cookie、password 默认脱敏。
- 长文本、工具结果、模型输出默认截断。
- 日志不进入 LLM context，不替代 trace。

这样可以在开发阶段快速看到 agent loop 的运行状态，同时避免把私密信息和大段上下文泄露到日志里。
