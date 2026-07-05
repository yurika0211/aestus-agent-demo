# Agent Runtime 配置项设计

本文档说明最小可用 Agent Runtime 中建议显式配置的参数。配置的目标不是把所有实现细节都暴露出来，而是把影响稳定性、成本、安全、调试和测试的关键开关放到配置层。

配置原则：

- 影响运行边界的参数必须显式配置。
- 影响模型成本和稳定性的参数必须显式配置。
- 工具有副作用或外部依赖时必须显式配置。
- 测试需要 mock 的部分必须显式配置。
- 不把内部临时变量、实现细节和过早扩展项暴露成配置。

## 1. 推荐配置结构

建议使用分组配置：

```yaml
agent:
  max_steps: 10
  max_tool_calls: 5
  max_consecutive_errors: 3
  max_runtime_ms: 60000
  stop_on_tool_error: false

llm:
  provider: openai
  model: ""
  temperature: 0.2
  max_output_tokens: 1024
  timeout_ms: 30000
  max_retries: 2

context:
  max_messages: 20
  max_tokens: 8000
  keep_recent_turns: 5
  compress_threshold: 0.8
  include_agent_thought: false
  tool_result_max_chars: 4000

session:
  store_type: sqlite
  ttl_seconds: 86400
  max_sessions_per_user: 20
  sqlite_path: ./data/aestus_agent.db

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
  default_timeout_ms: 5000
  max_retries: 1
  allow_parallel: false
  trace_args: true
  trace_result: true

parser:
  max_repair_attempts: 1
  require_structured_output: true
  allowed_actions:
    - final
    - tool_call
    - ask_user
    - stop
  expose_thought_to_user: false

trace:
  enabled: true
  log_level: info
  log_path: ./logs/agent.log
  include_model_output: false
  include_model_output_summary: true
  include_raw_provider_response: false
  include_tool_result: true
  include_tool_result_summary: true
  redact_secrets: true

test:
  use_mock_llm: true
  use_mock_tools: true
  seed: 1
  fixture_path: ./tests/fixtures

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

## 2. Agent Loop 配置

Agent loop 配置用于控制单次运行的边界，防止无限循环、过度调用工具或长时间占用资源。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `agent.max_steps` | `number` | `10` | 单次 Agent loop 最大循环次数 |
| `agent.max_tool_calls` | `number` | `5` | 单次请求最大工具调用次数 |
| `agent.max_consecutive_errors` | `number` | `3` | 连续错误达到该次数后停止 |
| `agent.max_runtime_ms` | `number` | `60000` | 单次 Agent 运行最大耗时 |
| `agent.stop_on_tool_error` | `boolean` | `false` | 工具失败后是否直接停止 |

建议：

- `max_steps` 必须存在，这是最重要的硬停止条件。
- `max_tool_calls` 应小于或等于 `max_steps`。
- `stop_on_tool_error` 默认设为 `false`，让模型有机会根据错误信息修正下一次调用。

## 3. LLM 配置

LLM 配置用于控制模型来源、模型行为和调用稳定性。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `llm.provider` | `string` | `openai` | 模型提供方 |
| `llm.model` | `string` | 空 | 使用的模型名称，应由环境或部署配置指定 |
| `llm.temperature` | `number` | `0.2` | 输出随机性 |
| `llm.max_output_tokens` | `number` | `1024` | 单次模型最大输出 token |
| `llm.timeout_ms` | `number` | `30000` | 模型调用超时时间 |
| `llm.max_retries` | `number` | `2` | 模型调用失败后的最大重试次数 |

建议：

- Agent Runtime 应优先使用低 temperature，提升结构化输出稳定性。
- `model` 不建议写死在代码里，便于本地测试和线上切换。
- `max_retries` 不宜过高，否则会掩盖模型服务异常并拉长响应时间。

## 4. Context 配置

Context 配置用于控制对话历史、工具结果和压缩策略。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `context.max_messages` | `number` | `20` | 最多保留多少条历史消息 |
| `context.max_tokens` | `number` | `8000` | 上下文 token 预算 |
| `context.keep_recent_turns` | `number` | `5` | 压缩时完整保留最近几轮对话 |
| `context.compress_threshold` | `number` | `0.8` | 超过 `max_tokens` 的多少比例后触发压缩 |
| `context.include_agent_thought` | `boolean` | `false` | 是否把 Agent 思考过程塞回上下文 |
| `context.tool_result_max_chars` | `number` | `4000` | 单个工具结果允许进入上下文的最大字符数 |

建议：

- 最小实现可以先按消息数和字符数裁剪，不必一开始实现复杂 token 统计。
- 工具结果必须限制长度，尤其是 search、read_docs 这类可能返回长文本的工具。
- 不建议把完整思考过程长期塞回上下文。更稳的做法是保留结构化决策和工具观察结果。

## 5. Session 配置

Session 配置用于满足多个用户、多个窗口互相隔离的要求。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `session.store_type` | `string` | `sqlite` | Session 存储方式，例如 `memory`、`sqlite`、`redis` |
| `session.ttl_seconds` | `number` | `86400` | Session 过期时间 |
| `session.max_sessions_per_user` | `number` | `20` | 单用户最大 session 数 |
| `session.sqlite_path` | `string` | `./data/aestus_agent.db` | SQLite 数据库路径 |

建议：

- MVP 文档方案统一使用 `sqlite`，测试可以切换为 `memory`。
- session key 至少应包含 `user_id` 和 `session_id`。
- 不同窗口必须使用不同 `session_id`，不能只按用户维度保存上下文。

## 6. Tools 全局配置

Tools 全局配置用于控制工具暴露、启用、超时、重试和 trace。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `tools.exposed` | `string[]` | `calculator/search/todo` | 暴露给 LLM 的工具 schema 列表 |
| `tools.enabled` | `string[]` | `calculator/search/todo` | Runtime 允许执行的工具列表 |
| `tools.expose_disabled_tools` | `boolean` | `false` | 是否允许把禁用工具也暴露给模型 |
| `tools.default_timeout_ms` | `number` | `5000` | 工具默认超时时间 |
| `tools.max_retries` | `number` | `1` | 工具失败后的默认重试次数 |
| `tools.allow_parallel` | `boolean` | `false` | 是否允许并行工具调用 |
| `tools.trace_args` | `boolean` | `true` | trace 中是否记录工具参数 |
| `tools.trace_result` | `boolean` | `true` | trace 中是否记录工具结果 |

建议：

- 最小 Agent loop 先不支持并行工具调用，避免状态合并复杂化。
- MVP 阶段建议 `tools.exposed == tools.enabled == ["calculator", "search", "todo"]`。
- LLM 只能看到 `tools.exposed` 中的工具，Runtime 只能执行 `tools.enabled` 中的工具。
- 禁用工具默认不暴露给模型，避免为了缓存牺牲安全边界。
- 工具超时必须存在，否则单个工具可能卡住整个 loop。

## 7. Tools 单独配置

不同工具需要各自的运行边界。

### 7.1 Calculator

```yaml
tools:
  calculator:
    enabled: true
    timeout_ms: 1000
    max_expression_length: 512
    precision_max: 12
```

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `tools.calculator.enabled` | `boolean` | `true` | 是否启用 calculator |
| `tools.calculator.timeout_ms` | `number` | `1000` | 计算超时 |
| `tools.calculator.max_expression_length` | `number` | `512` | 表达式最大长度 |
| `tools.calculator.precision_max` | `number` | `12` | 最大保留小数位 |

### 7.2 Search

dev/test 示例：

```yaml
tools:
  search:
    enabled: true
    mock: true
    top_k: 5
    timeout_ms: 3000
```

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `tools.search.enabled` | `boolean` | `true` | 是否启用 search |
| `tools.search.mock` | `boolean` | 按 profile | 是否使用 mock search |
| `tools.search.top_k` | `number` | `5` | 最大返回结果数 |
| `tools.search.timeout_ms` | `number` | `3000` | 搜索超时 |

Search 的 mock 默认值按 profile 区分：`dev/test` 默认为 `true`，`prod` 默认为 `false`。

### 7.3 Todo

```yaml
tools:
  todo:
    enabled: true
    storage: sqlite
```

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `tools.todo.enabled` | `boolean` | `true` | 是否启用 todo |
| `tools.todo.storage` | `string` | `sqlite` | todo 存储方式，默认复用 session SQLite 数据库 |

## 8. Parser 配置

Parser 配置用于控制 LLM 输出解析策略。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `parser.max_repair_attempts` | `number` | `1` | JSON 或结构化输出解析失败后的修复次数 |
| `parser.require_structured_output` | `boolean` | `true` | 是否强制模型输出结构化 action |
| `parser.allowed_actions` | `string[]` | `final/tool_call/ask_user/stop` | 允许的 action 类型 |
| `parser.expose_thought_to_user` | `boolean` | `false` | 是否把模型思考过程展示给用户 |

建议：

- 当前 MVP 需要支持追问、异常处理和预算停止，因此默认允许 `final`、`tool_call`、`ask_user`、`stop` 四类 action。
- 解析失败可以做一次修复，超过次数应停止并返回明确错误。
- 思考过程不建议直接展示给用户，最终答案应和内部决策分离。

## 9. Trace 配置

Trace 配置用于工具调用日志、执行日志和问题排查。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `trace.enabled` | `boolean` | `true` | 是否启用 trace |
| `trace.log_level` | `string` | `info` | 日志等级 |
| `trace.log_path` | `string` | `./logs/agent.log` | 日志输出路径 |
| `trace.include_model_output` | `boolean` | `false` | 是否记录模型完整原始输出 |
| `trace.include_model_output_summary` | `boolean` | `true` | 是否记录模型输出摘要 |
| `trace.include_raw_provider_response` | `boolean` | `false` | 是否记录 provider 原始响应 |
| `trace.include_tool_result` | `boolean` | `true` | 是否记录工具结果 |
| `trace.include_tool_result_summary` | `boolean` | `true` | 是否记录工具结果摘要 |
| `trace.redact_secrets` | `boolean` | `true` | 是否对敏感信息脱敏 |

建议：

- trace 至少记录 step、action、tool name、tool args summary、tool result summary、耗时和错误。
- 模型完整原始输出和 provider raw response 默认不记录；只有本地调试显式开启时才允许记录，并且必须脱敏。
- 线上环境要开启脱敏，避免 API key、用户隐私进入日志。
- 工具结果可以记录摘要，不一定记录完整内容。

## 10. Test 配置

测试配置用于让测试稳定、可复现。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `test.use_mock_llm` | `boolean` | `true` | 测试时是否使用 mock LLM |
| `test.use_mock_tools` | `boolean` | `true` | 测试时是否使用 mock tools |
| `test.seed` | `number` | `1` | 随机种子 |
| `test.fixture_path` | `string` | `./tests/fixtures` | 测试数据路径 |

建议：

- 单元测试默认使用 mock LLM，不依赖真实模型输出。
- 集成测试可以单独开启真实 LLM，但不要作为默认 CI 必跑项。
- mock tools 要覆盖成功、失败、超时、非法参数等场景。

## 11. 最小实现必须显式配置的参数

如果只做 MVP，优先保留这些配置：

```yaml
agent:
  max_steps: 10
  max_tool_calls: 5

llm:
  provider: openai
  model: ""
  temperature: 0.2
  timeout_ms: 30000

context:
  max_messages: 20
  tool_result_max_chars: 4000

session:
  store_type: sqlite
  sqlite_path: ./data/aestus_agent.db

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
  default_timeout_ms: 5000

parser:
  require_structured_output: true
  allowed_actions:
    - final
    - tool_call
    - ask_user
    - stop

trace:
  enabled: true
  include_model_output: false
  include_model_output_summary: true
```

这些配置直接影响 Agent 是否可控、是否能隔离 session、是否能调用工具、是否能排查问题。

## 12. 不建议过早配置化的内容

以下内容不建议在 MVP 阶段暴露为配置：

| 内容 | 原因 |
| --- | --- |
| 每个 prompt 片段 | 容易导致行为不可控，先放代码或模板中管理 |
| 复杂 planner 策略 | 当前需求只需要基本循环 |
| 多 Agent 路由策略 | 超出最小可用 Agent 范围 |
| 工具并发调度策略 | 状态合并复杂，MVP 先串行 |
| 长期记忆检索策略 | 当前只要求 session 内持续对话 |
| 复杂压缩算法参数 | 当前只要求基础压缩 |

配置项应该服务于当前运行时边界，不要把尚未稳定的设计提前变成公共接口。

## 13. 总结

对这个最小可用 Agent 来说，最值得显式配置的是：

- loop 上限：防止无限循环。
- LLM 参数：控制成本、延迟和输出稳定性。
- context 参数：支持多轮追问和基础压缩。
- session 参数：保证不同窗口互相隔离。
- tool 参数：控制可调用工具、超时和返回范围。
- parser 参数：保证模型输出可解析。
- trace 参数：满足工具调用日志和排查需求。
- test 参数：让测试可复现。

其他实现细节可以先留在代码里，等行为稳定后再逐步配置化。
