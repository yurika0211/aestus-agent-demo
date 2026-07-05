# Agent Loop 概念拆解

Agent loop 是 Agent 运行时的核心控制循环。它的职责不是让大模型一次性完成所有事情，而是把任务拆成多轮受控执行：模型判断下一步，系统执行动作，工具返回观察结果，运行时更新状态，然后继续下一轮，直到任务完成或触发停止条件。

一句话概括：

```text
LLM 负责生成候选决策，运行时代码负责约束、校验、执行、记录和终止。
```

## 1. 基本流程

典型 agent loop 可以拆成 6 个阶段：

```text
用户输入
  -> 构建运行状态
  -> 组装上下文
  -> 模型判断下一步
  -> 执行动作或调用工具
  -> 收集观察结果
  -> 更新状态
  -> 继续循环或输出最终结果
```

对应伪代码：

```ts
while (!state.done && state.step < maxSteps) {
  const context = buildContext(state);
  const decision = await model.generate(context, tools);

  const checkedDecision = validateDecision(decision);

  if (checkedDecision.type === "final") {
    state.done = true;
    return checkedDecision.result;
  }

  if (checkedDecision.type === "tool_call") {
    const observation = await toolExecutor.run({
      id: checkedDecision.tool_call_id,
      name: checkedDecision.tool,
      arguments: checkedDecision.arguments,
    });
    state = updateState(state, checkedDecision, observation);
    continue;
  }

  if (checkedDecision.type === "ask_user") {
    state.waitingForUser = true;
    return checkedDecision.question;
  }
}

return buildStoppedResult(state);
```

这个循环里最关键的点是：模型输出不是直接执行的事实，而是一个需要被代码层校验和调度的决策。

## 2. 核心概念

### 2.1 Goal

Goal 表示用户真正要达成的目标。它通常来自用户输入，但不能简单等同于用户原文。

需要记录的信息：

- 用户原始请求
- 解析后的目标
- 成功标准
- 约束条件
- 是否允许副作用操作
- 是否需要用户确认

示例：

```json
{
  "rawInput": "帮我修复登录失败的问题",
  "objective": "定位并修复登录失败",
  "successCriteria": ["能通过登录相关测试", "不破坏现有鉴权逻辑"],
  "constraints": ["不重置用户未提交代码"],
  "sideEffectsAllowed": true
}
```

### 2.2 State

State 是 agent loop 的运行时事实来源。它记录当前已经发生了什么、下一步还需要什么、哪些限制已经接近边界。

常见字段：

- `messages`: 对话和模型输出历史
- `steps`: 已执行循环次数
- `toolCalls`: 工具调用历史
- `observations`: 工具返回结果
- `plan`: 当前计划
- `facts`: 已确认事实
- `errors`: 错误记录
- `budgets`: token、时间、工具调用次数预算
- `done`: 是否完成
- `stopReason`: 停止原因

State 的设计要尽量结构化。不要把所有信息都塞进自然语言 prompt，否则后续无法稳定做校验、恢复和审计。

### 2.3 Context

Context 是每一轮传给模型的输入。它从 State 派生，但不应该等同于完整 State。

Context 构建时需要筛选：

- 当前目标
- 与当前步骤相关的历史
- 已确认事实
- 可用工具说明
- 当前约束
- 最近错误
- 必须遵守的输出 schema

长任务中，Context 需要压缩。完整历史可以放在 trace 中，模型上下文只保留有决策价值的部分。

### 2.4 Judgement

Judgement 是模型在当前状态下对下一步的判断。它可能包含：

- 当前任务是否完成
- 下一步应该调用哪个工具
- 是否需要用户补充信息
- 是否需要修改计划
- 是否应该停止

生产实现里不建议让 judgement 只有自然语言。更稳的做法是让模型输出结构化结果：

```json
{
  "type": "tool_call",
  "reason": "需要读取配置文件确认登录回调地址",
  "tool": "read_file",
  "arguments": {
    "path": "config/auth.ts"
  }
}
```

### 2.5 Action

Action 是运行时可执行的动作。常见类型：

- `final`: 输出最终结果
- `tool_call`: 调用工具
- `ask_user`: 请求用户补充信息
- `update_plan`: 更新计划
- `stop`: 主动停止

Action 必须可校验。比如：

- 工具是否存在
- 参数是否符合 schema
- 当前权限是否允许
- 是否超过预算
- 是否重复执行同一无效动作

### 2.6 Tool

Tool 是 agent loop 连接外部世界的能力，例如文件读取、代码编辑、命令执行、浏览器操作、检索、数据库查询等。

每个工具至少要定义：

- 名称
- 用途说明
- 输入 schema
- 输出 schema
- 超时时间
- 是否有副作用
- 是否可重试
- 权限边界
- 错误类型

工具设计要避免模糊能力。例如 `run_command` 很强，但风险也高；`read_file`、`search_text`、`apply_patch` 这类边界更清晰的工具更容易控制。

### 2.7 Observation

Observation 是工具执行后的返回结果。它不是最终答案，而是下一轮判断的输入。

Observation 应该包含：

- 工具名称
- 输入参数摘要
- 执行状态
- 标准输出或结构化结果
- 错误信息
- 耗时
- 是否截断

示例：

```json
{
  "tool": "run_tests",
  "status": "failed",
  "durationMs": 12840,
  "output": "LoginServiceTest failed: expected 200 got 401",
  "truncated": false
}
```

### 2.8 Result

Result 是 agent loop 对外返回的结果。它可以是最终答案，也可以是中断状态。

常见结果类型：

- `completed`: 已完成
- `need_user_input`: 等待用户输入
- `stopped`: 受限停止，例如预算耗尽、缺外部条件、安全拦截
- `failed`: 不可恢复失败

预算耗尽、缺少外部条件这类细分原因通过 `stopReason` 表达，例如 `max_steps_exceeded`、`max_tool_calls_exceeded`、`blocked`。

Result 不应该只是一段文本，还应携带停止原因和关键 trace 信息，方便上层系统展示和排查。

## 3. 与本目录文档的关系

当前 `agent_loop` 目录可以按下面方式组织：

```text
agent_loop/
  concept/README.md        # 本文：整体概念和设计边界
  input.md                 # 输入解析、目标提取、上下文构建
  judgement.md             # 模型判断、决策结构、状态转移
  function calling.md      # 工具注册、schema、执行器、安全边界
  result.md                # 最终输出、中断结果、错误结果
```

本文负责说明 agent loop 的完整心智模型；其他文档可以分别展开具体模块。

## 4. 关键工程问题

### 4.1 无限循环

Agent 最常见的问题是反复做无效动作，例如重复搜索、重复运行失败命令、重复修改同一处代码。

应对方式：

- 设置最大 step 数
- 设置最大工具调用数
- 记录最近 N 次 action
- 检测重复 action
- 检测连续相同错误
- 让停止原因显式化

示例停止条件：

```ts
const shouldStop =
  state.step >= limits.maxSteps ||
  state.toolCallCount >= limits.maxToolCalls ||
  state.tokenUsed >= limits.maxTokens ||
  state.repeatedFailureCount >= limits.maxRepeatedFailures ||
  state.elapsedMs >= limits.maxElapsedMs;
```

### 4.2 工具调用安全

工具调用是 agent loop 中风险最高的部分。需要区分只读工具和有副作用工具。

只读工具：

- 文件读取
- 代码搜索
- 文档检索
- 状态查询

有副作用工具：

- 文件写入
- 删除文件
- 执行 shell 命令
- 数据库写入
- 网络发布
- 发送消息

有副作用工具应增加权限控制和确认机制。对于高风险动作，还要在运行时代码层拦截，而不是只靠 prompt 要求模型谨慎。

### 4.3 上下文膨胀

长循环会导致上下文越来越大，进而带来成本、延迟和判断质量下降。

常用策略：

- 保留最近几轮完整交互
- 将旧 observation 摘要化
- 抽取 confirmed facts
- 将详细 trace 存到外部日志
- 对工具输出做截断和结构化
- 针对当前任务动态选择相关历史

需要避免把完整命令输出、完整文件内容、完整日志一直塞回模型。

### 4.4 非确定性

LLM 输出有随机性，不能把关键控制逻辑完全交给模型。

应该放在代码里的逻辑：

- schema 校验
- 工具路由
- 权限判断
- 预算限制
- 状态转移
- 重试策略
- 完成条件判断
- trace 记录

模型可以提供判断和候选动作，但最终能不能执行，应由运行时决定。

### 4.5 错误恢复

Agent loop 必须把错误当成常态处理。

常见错误：

- 模型输出格式错误
- 工具参数不合法
- 工具执行超时
- 命令返回非零退出码
- 网络失败
- 文件不存在
- 权限不足
- 上下文过长

恢复策略：

- 对模型结构化输出做一次有限重试
- 对可重试工具错误使用 backoff
- 把错误压缩成清晰 observation 返回模型
- 对不可恢复错误直接停止
- 对连续重复失败触发停止

### 4.6 可观测性

没有 trace 的 agent loop 很难调试。至少需要记录：

- 每轮 step 编号
- 输入上下文摘要
- 模型原始输出
- 解析后的 action
- 工具名称和参数
- 工具结果摘要
- token 用量
- 耗时
- 错误信息
- 停止原因

建议 trace 结构：

```json
{
  "runId": "run_001",
  "step": 3,
  "decision": {
    "type": "tool_call",
    "tool": "run_tests"
  },
  "observation": {
    "status": "failed",
    "summary": "LoginServiceTest failed"
  },
  "usage": {
    "inputTokens": 4210,
    "outputTokens": 318
  },
  "durationMs": 15200
}
```

## 5. 推荐模块拆分

一个可维护的 agent loop 可以拆成这些模块：

```text
AgentRuntime
  LoopController
  AgentState
  ContextBuilder
  ModelClient
  DecisionParser
  PolicyGuard
  ToolRegistry
  ToolExecutor
  MemoryStore
  TraceLogger
  ResultBuilder
```

职责说明：

| 模块 | 职责 |
| --- | --- |
| `LoopController` | 控制循环、预算、停止条件 |
| `AgentState` | 保存运行状态和已确认事实 |
| `ContextBuilder` | 从 state 生成模型上下文 |
| `ModelClient` | 调用模型 |
| `DecisionParser` | 解析并校验模型输出 |
| `PolicyGuard` | 权限、安全和预算检查 |
| `ToolRegistry` | 管理工具定义和 schema |
| `ToolExecutor` | 执行工具、处理超时和错误 |
| `MemoryStore` | 保存长期记忆或外部上下文 |
| `TraceLogger` | 记录每一步执行过程 |
| `ResultBuilder` | 生成最终结果或中断结果 |

## 6. 状态机视角

生产系统里，可以把 agent loop 建模成状态机，而不是开放式聊天。

```text
idle
  -> planning
  -> deciding
  -> executing_tool
  -> observing
  -> deciding
  -> completed

可能的中断状态：
  -> waiting_user
  -> stopped
  -> failed
```

这种方式的好处是每个状态能做什么非常明确，也更容易测试。

## 7. 实现细节建议

### 7.1 决策输出使用结构化 schema

不要依赖模型输出散文后再用字符串解析。推荐用明确 schema：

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
      missing_information: string[];
      reason?: string;
    }
  | {
      type: "stop";
      reason: string;
      message: string;
    };
```

### 7.2 工具结果要结构化

工具不要只返回字符串。至少要有状态和错误类型：

```ts
type ToolObservation = {
  tool: string;
  status: "success" | "failed" | "timeout";
  data?: unknown;
  output?: string;
  error?: {
    code: string;
    message: string;
    recoverable: boolean;
  };
  durationMs: number;
};
```

### 7.3 完成条件要能验证

不要只让模型说“完成了”。最好用可验证信号辅助判断：

- 测试是否通过
- 文件是否已生成
- API 是否返回成功
- 目标结果是否存在
- 用户是否确认
- checklist 是否全部完成

模型可以判断语义完成，但系统应尽量用客观证据确认。

### 7.4 Prompt 只表达策略，代码执行约束

Prompt 可以告诉模型：

- 当前目标是什么
- 可用工具有哪些
- 输出格式是什么
- 什么情况下结束

但真正的限制要放在代码里：

- 最大循环数
- 哪些工具可用
- 哪些路径可访问
- 哪些命令禁止执行
- 是否需要用户确认

### 7.5 支持 resume

复杂任务可能被中断。Agent loop 应能从 trace 或 state 恢复。

需要持久化：

- run id
- goal
- state
- step history
- tool observations
- budget usage
- stop reason

恢复时不要简单重放所有消息，而是重建当前 state，再生成新的 context。

## 8. 最小可行版本

如果先做 MVP，建议只实现这些能力：

- 单 agent loop
- 明确 step limit
- 工具 registry
- 结构化 decision
- 结构化 observation
- 基础 trace logger
- final / tool_call / ask_user / stop 四种 action
- 连续失败停止
- 上下文摘要或截断

MVP 伪代码：

```ts
async function runAgent(input: UserInput): Promise<AgentResult> {
  let state = createInitialState(input);

  while (canContinue(state)) {
    const context = buildContext(state);
    const rawDecision = await modelClient.generate(context);
    const decision = parseDecision(rawDecision);

    traceLogger.recordDecision(state.runId, decision);

    if (decision.type === "final") {
      return resultBuilder.completed(state, decision.answer);
    }

    if (decision.type === "ask_user") {
      return resultBuilder.needUserInput(state, decision.question);
    }

    if (decision.type === "tool_call") {
      const checked = policyGuard.check(decision, state);
      if (!checked.allowed) {
        state = recordPolicyRejection(state, checked.reason);
        continue;
      }

      const observation = await toolExecutor.run(decision);
      state = updateState(state, decision, observation);
      traceLogger.recordObservation(state.runId, observation);
      continue;
    }
  }

  return resultBuilder.stopped(state);
}
```

## 9. 设计原则

- 模型负责判断，不负责最终控制权。
- 状态必须结构化，不要只靠聊天历史。
- 工具必须有 schema、权限和超时。
- 每一轮都要能被 trace 复盘。
- 停止条件必须明确且由代码强制。
- 长上下文要摘要，不要无限堆历史。
- 有副作用动作要做安全边界。
- 完成判断要尽量有可验证证据。

## 10. 常见误区

| 误区 | 问题 | 推荐做法 |
| --- | --- | --- |
| 让模型自由决定所有事情 | 不稳定、不可审计、容易越权 | 用状态机和 policy guard 约束 |
| 把完整历史都塞进 prompt | 成本高、上下文污染 | 摘要旧历史，保留关键事实 |
| 工具只返回纯文本 | 难以判断错误类型 | 返回结构化 observation |
| 没有 step limit | 容易无限循环 | 设置预算和停止条件 |
| 只靠 prompt 保证安全 | 模型可能忽略约束 | 在代码层做权限检查 |
| 没有 trace | 出问题无法定位 | 记录每轮 decision/action/observation |
| 完成条件只靠模型说了算 | 容易误报完成 | 加测试、检查、用户确认等验证信号 |

## 11. 总结

Agent loop 的本质是一个受控的“判断-行动-观察-更新”循环。要把它做稳定，重点不在于让模型一次性更聪明，而在于把运行时边界设计清楚：

- 输入如何变成目标
- 状态如何保存事实
- 模型如何输出可校验决策
- 工具如何被安全执行
- 结果如何反馈给下一轮
- 系统如何判断完成或停止

只有这些边界明确后，Agent 才能从 demo 走向可维护的运行时系统。
