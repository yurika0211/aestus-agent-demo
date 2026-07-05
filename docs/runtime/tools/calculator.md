# Calculator Tool 设计说明

Calculator tool 用于让 Agent 执行确定性的数学计算。它的价值不在于替代模型推理，而是把数值计算、单位换算、表达式求值这类需要准确结果的任务交给可验证的工具执行。

## 1. Tool 名称

推荐名称：

```text
calculator
```

命名原则：

- 使用小写英文。
- 使用稳定、短小、语义明确的名称。
- 不在名称里加入实现细节，例如 `python_calculator`、`eval_calculator`。
- 不在名称里表达临时能力，例如 `simple_calculator_v1`。

不推荐：

```text
calc
math_tool
execute_formula
python_eval
```

原因：

- `calc` 太短，语义不够明确。
- `math_tool` 范围过大，容易让模型误以为能做证明、建模、符号推导。
- `execute_formula` 容易暗示可以执行任意表达式。
- `python_eval` 暴露实现，并且会让安全边界变模糊。

## 2. Tool 描述

推荐描述：

```text
Evaluate a deterministic arithmetic expression and return the numeric result.
Use this tool for calculations that require exact numeric execution, such as arithmetic,
percentages, powers, roots, and unit-safe intermediate computations.
Do not use it for symbolic proof, open-ended mathematical reasoning, code execution,
or expressions with side effects.
```

如果系统主要使用中文，也可以写成：

```text
执行确定性的算术表达式并返回数值结果。
适用于加减乘除、百分比、幂、开方、括号优先级和需要精确数值结果的中间计算。
不要用于数学证明、开放式推理、代码执行或任何带副作用的表达式。
```

描述要告诉模型三件事：

- 这个工具能做什么。
- 什么时候应该使用。
- 什么时候不应该使用。

描述不要写得过宽。Calculator tool 应该是“确定性数值计算工具”，不是“数学专家工具”。

## 3. 参数 Schema

推荐只暴露一个核心参数：`expression`。

```json
{
  "type": "object",
  "properties": {
    "expression": {
      "type": "string",
      "description": "A deterministic arithmetic expression to evaluate. Allowed operators include +, -, *, /, %, ^, parentheses, decimals, and supported math functions such as sqrt, abs, min, max, round. The expression must not contain code, variable assignment, file access, network access, or side effects."
    },
    "precision": {
      "type": "integer",
      "description": "Optional number of decimal places to round the result to.",
      "minimum": 0,
      "maximum": 12
    }
  },
  "required": ["expression"],
  "additionalProperties": false
}
```

### 3.1 最小参数

最小可用版本：

```json
{
  "type": "object",
  "properties": {
    "expression": {
      "type": "string",
      "description": "A deterministic arithmetic expression to evaluate."
    }
  },
  "required": ["expression"],
  "additionalProperties": false
}
```

最小版本适合 MVP，但需要在执行器里做严格表达式解析，不能直接使用语言内置的 `eval`。

### 3.2 推荐参数说明

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `expression` | `string` | 是 | 待计算的确定性算术表达式 |
| `precision` | `integer` | 否 | 结果保留的小数位，建议范围 `0-12` |

### 3.3 不建议的参数

不建议加入这些参数：

| 参数 | 问题 |
| --- | --- |
| `code` | 容易变成任意代码执行 |
| `language` | calculator 不应该暴露执行语言 |
| `variables` | 会引入表达式绑定、类型校验和注入问题，MVP 阶段不需要 |
| `allowEval` | 安全边界不应该交给模型决定 |
| `mode` | 如果模式过多，模型容易误用 |

如果后续确实需要变量，建议使用独立 schema：

```json
{
  "type": "object",
  "properties": {
    "expression": {
      "type": "string"
    },
    "variables": {
      "type": "object",
      "additionalProperties": {
        "type": "number"
      }
    }
  },
  "required": ["expression"],
  "additionalProperties": false
}
```

变量名需要限制为安全标识符，例如 `^[a-zA-Z_][a-zA-Z0-9_]*$`。

## 4. 支持范围

推荐支持：

- 加法：`1 + 2`
- 减法：`10 - 3`
- 乘法：`4 * 5`
- 除法：`8 / 2`
- 取模：`10 % 3`
- 幂运算：`2 ^ 8`
- 括号：`(1 + 2) * 3`
- 小数：`12.5 * 0.08`
- 负数：`-5 + 2`
- 常用函数：`sqrt(16)`、`abs(-3)`、`min(1, 2)`、`max(1, 2)`、`round(3.14159, 2)`

谨慎支持：

- 三角函数
- 对数函数
- 科学计数法
- 大整数
- 高精度小数
- 单位换算

不应支持：

- 文件访问
- 网络访问
- 系统命令
- 变量赋值
- 函数定义
- 循环
- 条件语句
- 导入模块
- 任意代码执行

## 5. 返回结构

推荐返回结构：

```json
{
  "status": "success",
  "result": 42,
  "resultText": "42",
  "expression": "40 + 2",
  "precision": null
}
```

失败时：

```json
{
  "status": "failed",
  "error": {
    "code": "invalid_expression",
    "message": "Expression contains unsupported token: import",
    "recoverable": true
  },
  "expression": "import os"
}
```

字段说明：

| 字段 | 说明 |
| --- | --- |
| `status` | `success`、`failed` 或 `timeout` |
| `result` | 数值结果，适合程序继续处理 |
| `resultText` | 字符串结果，避免大数或精度展示问题 |
| `expression` | 实际执行的表达式 |
| `precision` | 使用的小数精度 |
| `error.code` | 稳定错误码 |
| `error.message` | 给模型和日志阅读的错误说明 |
| `error.recoverable` | 是否允许模型修正后重试 |

## 6. 错误码

推荐错误码：

| 错误码 | 含义 | 是否可恢复 |
| --- | --- | --- |
| `invalid_expression` | 表达式语法错误 | 是 |
| `unsupported_token` | 包含不支持的字符或语法 | 是 |
| `division_by_zero` | 除以零 | 是 |
| `overflow` | 结果超过允许范围 | 是 |
| `precision_out_of_range` | `precision` 超出允许范围 | 是 |
| `timeout` | 计算超时 | 可视情况 |
| `internal_error` | 工具内部错误 | 否 |

错误信息要短，且能指导模型修正下一次调用。

## 7. 安全设计

Calculator tool 的核心安全原则：

```text
只解析数学表达式，不执行代码。
```

实现时应注意：

- 不直接使用 JavaScript `eval`。
- 不直接使用 Python `eval`。
- 使用白名单 tokenizer / parser。
- 限制表达式长度。
- 限制括号深度。
- 限制函数白名单。
- 限制计算耗时。
- 限制结果大小。
- 禁止变量赋值和函数定义。
- 禁止访问运行时环境。

建议限制：

| 项 | 建议值 |
| --- | --- |
| 表达式最大长度 | 512 字符 |
| 最大括号深度 | 16 |
| 最大函数嵌套 | 8 |
| 最大执行时间 | 100ms |
| 最大结果绝对值 | `1e100` |
| `precision` 范围 | `0-12` |

## 8. Agent 调用策略

模型应该在这些场景调用 calculator：

- 用户明确要求计算。
- 回答中依赖精确数值。
- 需要校验模型心算结果。
- 多步骤任务中存在中间数值计算。
- 金额、比例、百分比、计数等结果需要准确。

模型不应该在这些场景调用 calculator：

- 纯概念解释。
- 数学证明。
- 代码执行。
- 需要查外部数据。
- 用户问题缺少必要数字。
- 表达式不确定或存在歧义。

调用示例：

```json
{
  "tool": "calculator",
  "arguments": {
    "expression": "(1280 * 0.15) + 36",
    "precision": 2
  }
}
```

返回后，Agent 应把工具结果作为 observation，再生成面向用户的自然语言回答。

## 9. 最小实现接口

TypeScript 类型示例：

```ts
type CalculatorInput = {
  expression: string;
  precision?: number;
};

type CalculatorResult =
  | {
      status: "success";
      result: number;
      resultText: string;
      expression: string;
      precision?: number;
    }
  | {
      status: "failed" | "timeout";
      error: {
        code:
          | "invalid_expression"
          | "unsupported_token"
          | "division_by_zero"
          | "overflow"
          | "precision_out_of_range"
          | "timeout"
          | "internal_error";
        message: string;
        recoverable: boolean;
      };
      expression: string;
    };
```

Tool 注册示例：

```ts
const calculatorTool = {
  name: "calculator",
  description:
    "Evaluate a deterministic arithmetic expression and return the numeric result. Use for exact arithmetic, percentages, powers, roots, and numeric intermediate computations. Do not use for symbolic proof, code execution, or expressions with side effects.",
  parameters: {
    type: "object",
    properties: {
      expression: {
        type: "string",
        description:
          "A deterministic arithmetic expression to evaluate. Allowed operators include +, -, *, /, %, ^, parentheses, decimals, and supported math functions such as sqrt, abs, min, max, round. The expression must not contain code, variable assignment, file access, network access, or side effects.",
      },
      precision: {
        type: "integer",
        description: "Optional number of decimal places to round the result to.",
        minimum: 0,
        maximum: 12,
      },
    },
    required: ["expression"],
    additionalProperties: false,
  },
};
```

## 10. 最小实现伪代码

```ts
async function runCalculator(input: CalculatorInput): Promise<CalculatorResult> {
  if (input.expression.length > 512) {
    return failed("invalid_expression", "Expression is too long", true);
  }

  if (input.precision !== undefined && (input.precision < 0 || input.precision > 12)) {
    return failed("precision_out_of_range", "Precision must be between 0 and 12", true);
  }

  const tokens = tokenize(input.expression);
  ensureOnlyAllowedTokens(tokens);

  const ast = parseArithmeticExpression(tokens);
  const result = evaluateAst(ast, {
    functions: ["sqrt", "abs", "min", "max", "round"],
    timeoutMs: 100,
    maxAbsValue: 1e100,
  });

  const rounded =
    input.precision === undefined ? result : roundToPrecision(result, input.precision);

  return {
    status: "success",
    result: rounded,
    resultText: String(rounded),
    expression: input.expression,
    precision: input.precision,
  };
}
```

这里的重点是 `tokenize -> parse -> evaluateAst`，而不是把表达式交给语言运行时执行。

## 11. 总结

Calculator tool 应该设计成一个边界很窄的确定性工具：

- 名称使用 `calculator`。
- 描述强调“确定性算术计算”，同时明确禁止代码执行和开放式数学推理。
- 参数优先保持简单，MVP 只需要 `expression`，可选 `precision`。
- 返回结果要结构化，成功和失败都要有稳定格式。
- 实现必须用白名单解析器，不能直接 `eval`。

这样 Agent 才能稳定地把数值计算交给工具，同时保持运行时安全和可调试。
