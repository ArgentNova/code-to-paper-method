# code-to-paper-method

把代码实现、训练流程、配置和你的口头说明，整理成论文里的 Method 部分。

## 适用场景

- 你已经有代码、函数、训练脚本、配置或推理流程
- 你想把工程实现改写成更像论文的方法描述
- 你想得到更学术化的模块命名、贡献点包装和 Method 草稿
- 你不想凭空虚构模块、实验或理论结论

## 它会做什么

输入代码与说明后，这个 Skill 会：

- 还原真实实现流程
- 区分方法设计和普通工程细节
- 提炼问题-机制-效果链条
- 把工程命名改成更像论文的方法命名
- 组织成 framework / components / objective / training / inference 叙事
- 输出更像 ML/CV/NLP 论文的 Method 文案
- 标出哪些强结论目前证据不足

## 工作原则

- 只基于代码和你的描述，不编造模块、实验、理论或结果
- 默认采用更强的论文包装，但不越界
- 更关注方法抽象，不做逐行代码复述
- 会主动审查哪些说法过强

## 默认输出

如果你不指定格式，通常会输出这些部分：

1. Method Positioning
2. Core Problem
3. Method Overview
4. Component Breakdown
5. Objective / Loss Design
6. Training Procedure
7. Inference / Testing Procedure
8. Comparison to Baseline
9. Contribution Framing
10. Polished Method Section
11. Risk Check

## 推荐输入方式

建议按下面结构提供信息：

```md
# Project / Method Name
方法名

# Research Task
你要解决什么任务

# Problem I Want to Solve
现有方法的问题

# Baseline / Reference Method
你的基线是什么

# What I Changed
你改了哪些机制

# Core Code Files
关键代码文件

# Important Classes / Functions
关键类和函数

# Model / Pipeline Flow
整体流程

# Training Procedure
训练方式、loss、stage、攻击或增强

# Inference / Testing Procedure
测试时怎么跑

# Important Signals / Variables
关键变量含义

# Why I Think This Matters
你认为它为什么有效

# What I Hope the Paper Emphasizes
希望论文强调什么

# Style Preference
例如：Strong paper packaging

# Things That Must Not Be Overstated
哪些点不能夸大

# Output Request
你想要哪些输出
```

## 典型用法

### 1. 让它读代码后写 Method

```md
请基于这些文件帮我写论文方法部分：
- src/pipeline/inverse_pipeline.py
- src/models/unet_with_inversion_control.py
- src/losses/attribution_loss.py
- src/train/train_zinv.py

目标：写得像 CVPR method section，但不要夸大 novelty。
```

### 2. 让它做“代码到论文”的强包装

```md
我已经实现好了方法，帮我把工程逻辑包装成论文方法。
重点强调：robustness、prompt-independent inference、compatibility with baseline。
不要虚构实验和理论。
```

### 3. 只做模块命名和贡献点

```md
下面是我的核心模块，请帮我：
1. 改成 paper-friendly names
2. 写 3 版 contributions
3. 标出哪些 claim 容易过强
```

## 输出风格

- 偏学术论文表达
- 默认比普通技术说明更像 paper writing
- 默认比保守解释更会包装
- 但不会把普通工程细节硬吹成新方法

## 两种工作模式

### Conservative Academic Abstraction

更忠实，适合早期草稿。

### Enhanced Paper Packaging

更强的论文包装、命名和贡献表达。

默认使用 Enhanced Paper Packaging。

## 不会做的事

- 编造不存在的模块
- 编造实验结果
- 编造理论证明
- 把标准组件硬说成创新点
- 在代码不支持时写过强结论

## 示例

参考：

- `examples/example_input.md`
- `examples/example_output.md`
