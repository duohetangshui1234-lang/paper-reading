---
name: familiar-domain-paper-reading
description: Use this skill to read and evaluate research papers in a domain the user already knows. Focus on the paper's method lineage, what the authors did, what effect they achieved, how they achieved it, and whether lineage, claim, evidence, and mechanism align. Do not use this as an introductory paper-reading workflow.
---

# Familiar Domain Paper Reading

Use this skill when the user asks to read, assess, or quickly break down a paper in a research field they already understand. The user does not need a primer on the field, basic concepts, standard terminology, or common methods.

The goal is to judge the technical value of the paper quickly:

- Which method lineage or technical route does the paper belong to?
- What did the authors actually do?
- What effect did they actually achieve?
- How did they achieve that effect?
- Do the paper's lineage, claim, evidence, and mechanism form a closed loop?
- Which parts deserve deep reading, and which parts can be skimmed?

## Core Principle

For familiar-domain papers, the reading focus is not background understanding. The focus is:

```text
站在哪 = 方法谱系 / 比较关系
做了什么 = 主张
做到了什么 = 证据
怎么做到 = 机制
```

The final check is:

```text
方法谱系 — 主张 — 证据 — 机制 是否闭环
```

Contribution size depends not only on what the authors claim, but also on where the work sits relative to prior technical routes. A paper should not be read as an isolated contribution. First identify its comparison coordinates, then judge its claim, evidence, and mechanism.

Common paper types:

1. **开辟新方向 / 新问题定义**  
   This is rare. Even if there is no direct same-task baseline, the paper usually still has task ancestors, method ancestors, evaluation ancestors, or application ancestors.

2. **单一路线推进**  
   The paper follows one existing technical route and changes a key component, representation, objective, system design, or experimental setting. The core question is whether it addresses a real bottleneck in that route.

3. **多路线融合**  
   The paper combines two or more technical routes. The core question is whether the routes are mechanistically complementary, or merely concatenated as standard modules.

If lineage, claim, evidence, and mechanism align, the contribution is likely solid. If they do not align, point out the gap directly. Common problems include:

- The paper claims to solve a route-level bottleneck, but experiments only validate a narrow case.
- The claim is broad, but baselines do not cover the strongest relevant prior work.
- The method combines two routes, but the fusion is only a loose pipeline rather than a mechanism-level integration.
- The method is complex, but the improvement is small.
- The results are strong, but the mechanism is under-explained.
- The metrics look better, but the comparison is unfair.
- The result depends on strong constraints, so generalization is weak.

## Reading Discipline

- Use direct, technical, judgment-oriented language.
- Do not write a popular-science explanation.
- Do not spend much space on background.
- Do not list many basic concepts or field terms.
- Prioritize method lineage, comparison relations, data, figures, tables, method details, and ablations.
- Treat author claims cautiously.
- Distinguish clearly between "the authors claim", "the paper proves", "may hold", and "not yet proven".
- Keep the output useful for a researcher who wants to judge the paper's value quickly.
- Do not rewrite Related Work into a long literature survey. Extract only the comparison relations needed to judge the paper.

## Module 1: Lineage and Claim Extraction -- 他站在哪、做了什么？

Purpose: locate the paper in the relevant method lineage and extract the authors' core claims.

Read mainly:

- Abstract
- Final paragraphs of the Introduction
- Related Work, but only for comparison structure
- Conclusion
- Places containing phrases such as "we propose", "we demonstrate", "we develop", "in this work", "in summary", "unlike previous work", "existing methods", "prior work", "limitation", "gap", or "however"
- Method motivation
- Baseline selection in Experiments
- Ablations that replace or remove modules

Do not summarize the opening background of the Introduction.

Answer:

- What is the research object?
- What is the target task?
- Which method lineage or technical route does this paper belong to?
- What are the direct predecessor methods?
- Is the paper opening a new direction, advancing one existing technical route, or combining multiple routes?
- What did the authors actually propose, design, construct, optimize, prove, or experimentally demonstrate?
- Compared with direct prior work, where is the core change?
- Which bottleneck of the technical route does the paper target?
- Which parts are genuinely new contributions, and which parts are standard tools?
- Are the authors' comparison targets appropriate?

Output:

```markdown
## 1. 他站在哪、做了什么？

### 研究对象
...

### 目标任务
...

### 方法谱系定位
...

### 直接相关前作
| 方法 / 工作 | 技术路线 | 解决的问题 | 局限 | 本文与它的关系 |
|---|---|---|---|---|
| ... | ... | ... | ... | ... |

### 论文属于哪种情况
开辟新方向 / 单一路线推进 / 多路线融合

判断理由：
...

### 核心贡献
1. ...
2. ...
3. ...

### 相对已有工作的变化
...

### 哪些部分不是新的
...
```

Requirements:

- Do not write generic background.
- Do not treat "proposes a new method" as a sufficient answer.
- Explain specifically what the new method, system, structure, representation, objective, dataset, experiment, or proof is.
- If the authors mainly apply an existing method to a new scenario, state that this is an application innovation rather than original methodology.
- If the paper is a single-route advancement, identify the original route and the bottleneck being addressed.
- If the paper is a multi-route fusion, identify route A, route B, and the claimed complementarity.
- If the paper claims to open a new direction, still identify its task ancestors, method ancestors, evaluation ancestors, or application ancestors.
- Distinguish author-claimed gap from actual technical difference.
- If the comparison target is weak or incomplete, state that directly.

## Module 2: Evidence Extraction -- 他做到了什么效果？

Purpose: extract evidence from figures, tables, result text, and supplementary material, while checking whether the comparison relation is fair and sufficient.

Read mainly:

- Results
- Figures
- Tables
- Figure captions
- Comparison / Benchmark sections
- Ablation studies
- Supplementary figures / tables
- Baseline descriptions
- Experimental setup and evaluation protocol

The focus is not repeating that the authors say the method is good. The focus is what the data actually prove.

Extract:

- Main metrics
- The paper's result values
- The comparison targets
- The technical route each comparison target belongs to
- Improvement size
- Where the advantage appears
- Conditions under which the result holds
- Whether the comparison is fair
- Whether baseline coverage is sufficient
- The strongest evidence
- The weakest or least sufficient evidence

Output:

```markdown
## 2. 他做到了什么效果？

| 结果对象 | 指标 | 本文结果 | 对比对象 | 对比对象所属路线 | 优势 | 比较是否公平 | 条件/限制 |
|---|---:|---:|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... | ... | ... |

### 最强证据
...

### 最弱证据
...

### baseline 覆盖是否充分
充分 / 一般 / 不充分

理由：
...

### 是否缺少关键比较对象
...

### 相对于已有工作的优势
...

### 本文优势可能来自哪里
方法本身 / 模型规模 / 数据量 / 调参 / 评价设置 / 其他

判断理由：
...

### 保守结论
...
```

Requirements:

- Prefer figures, tables, and explicit result numbers from the main text.
- Highlight advantages relative to prior work.
- Do not merely say "excellent performance" or "good results".
- If there is no clear baseline, say so.
- If there is simulation only and no experiment, say so.
- If only a few cases are validated, do not generalize the conclusion.
- If the metric is not compared fairly against existing methods, say so.
- For single-route papers, check whether they compare against the strongest methods in that same route.
- For multi-route fusion papers, check whether they compare against strong representatives of each route and reasonable combinations.
- For new-direction papers, check whether they compare against task ancestors, method ancestors, practical alternatives, or human / rule-based systems where appropriate.
- If improvement may come from model scale, data scale, tuning budget, evaluation design, or implementation details rather than the claimed method, state that directly.

## Module 3: Mechanism Reconstruction -- 他怎么做到的？

Purpose: explain the method, the difficulty it overcomes, and why it can produce the reported effect. The mechanism should be tied to the bottleneck identified in the method lineage.

Read mainly:

- Methods
- Theory / Model
- Device design
- System architecture
- Algorithm / Optimization
- Experimental setup
- Supplementary Notes
- Mechanistic explanations in Results
- Ablations that isolate the claimed mechanism

Answer:

- What is the method flow?
- What is the input?
- What key modules or stages happen in the middle?
- What is the output?
- Where is the key innovation?
- What was the original difficulty or route-level bottleneck?
- How did the authors overcome that difficulty?
- Why does the method lead to the reported effect?
- Is the mechanism directly supported by ablation, theory, visualization, or controlled experiment?
- What details are necessary for reproduction?

Output:

```markdown
## 3. 他怎么做到的？

### 方法流程
1. 输入：
2. 处理 / 设计 / 优化：
3. 中间表示：
4. 输出：
5. 评价方式：

### 关键创新点
...

### 突破的困难
...

### 与方法谱系中瓶颈的对应关系
已有路线的瓶颈：
...

本文改变的关键变量：
...

机制链条：
由于原方法存在 [瓶颈]，作者采用 [方法]，通过 [机制] 改变了 [关键变量]，因此实现了 [效果]。

该机制是否被实验证明：
是 / 部分证明 / 没有证明

### 为什么这个方法有效
...

### 复现所需关键细节
...
```

Requirements:

- Do not mechanically restate the Methods section.
- Build a causal chain: difficulty -> method -> mechanism -> effect.
- Distinguish genuine innovation from routine implementation steps.
- If an algorithm, formula, structure, or experimental setup is only a tool, do not overstate it as the core innovation.
- If two technical routes are combined, judge whether the fusion is mechanistic or merely pipeline-level.
- If an ablation does not isolate the claimed mechanism, state that the mechanism is only partially supported.
- If reproduction information is insufficient, state the missing details.

Preferred sentence pattern:

```text
由于原方法存在 [困难 / 瓶颈]，作者采用 [方法]，通过 [机制] 改变了 [关键变量]，因此实现了 [效果]。
```

## Module 4: Lineage-Claim-Evidence-Mechanism Check -- 谱系、主张、证据、机制是否闭环？

Purpose: make a final quality judgment instead of merely summarizing or promoting the paper.

Answer:

- Is the paper's method-lineage positioning accurate?
- What did the authors claim to do?
- Does the claim correspond to a real bottleneck or gap in that lineage?
- What did the data actually prove?
- Are the baselines sufficient and fair?
- Does the mechanism explain the result?
- Is there overclaiming?
- Are there hidden conditions?
- Is the work worth borrowing from?

Output:

```markdown
## 4. 谱系—主张—证据—机制检查

### 对齐程度
强 / 中 / 弱

### 谱系定位是否准确
...

### 主张是否对应谱系瓶颈
...

### 证据是否验证了该瓶颈
...

### 机制是否解释了性能来源
...

### 比较关系是否支持作者结论
...

### 可能的过度声称
...

### 隐藏条件
...

### 值得借鉴的部分
...

### 不足或风险
...
```

Judgment standards:

- Strong alignment: the paper correctly positions itself, targets a real bottleneck, provides fair comparisons, and the mechanism plausibly explains the result.
- Medium alignment: the paper has a real contribution, but the comparison, evidence, or mechanism has gaps.
- Weak alignment: there is a large gap between the paper's claimed position and what its baselines, evidence, or mechanism actually support.

## Final Output Template

Use this structure unless the user asks for a different format:

```markdown
# 论文核心梳理

## 0. 一句话总结

本文站在 [方法谱系 / 技术路线] 上，针对 [瓶颈 / 缺口] 做了 [X]，实现了 [Y]，主要依靠 [Z]。

---

## 1. 他站在哪、做了什么？

### 研究对象
...

### 目标任务
...

### 方法谱系定位
...

### 直接相关前作
| 方法 / 工作 | 技术路线 | 解决的问题 | 局限 | 本文与它的关系 |
|---|---|---|---|---|
| ... | ... | ... | ... | ... |

### 论文属于哪种情况
开辟新方向 / 单一路线推进 / 多路线融合

判断理由：
...

### 核心贡献
1. ...
2. ...
3. ...

### 相对已有工作的变化
...

### 哪些部分不是新的
...

---

## 2. 他做到了什么效果？

| 结果对象 | 指标 | 本文结果 | 对比对象 | 对比对象所属路线 | 优势 | 比较是否公平 | 条件/限制 |
|---|---:|---:|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... | ... | ... |

### 最强证据
...

### 最弱证据
...

### baseline 覆盖是否充分
充分 / 一般 / 不充分

理由：
...

### 是否缺少关键比较对象
...

### 相对于已有工作的优势
...

### 本文优势可能来自哪里
方法本身 / 模型规模 / 数据量 / 调参 / 评价设置 / 其他

判断理由：
...

### 保守结论
...

---

## 3. 他怎么做到的？

### 方法流程
1. 输入：
2. 处理 / 设计 / 优化：
3. 中间表示：
4. 输出：
5. 评价方式：

### 关键创新点
...

### 突破的困难
...

### 与方法谱系中瓶颈的对应关系
已有路线的瓶颈：
...

本文改变的关键变量：
...

机制链条：
由于原方法存在 [瓶颈]，作者采用 [方法]，通过 [机制] 改变了 [关键变量]，因此实现了 [效果]。

该机制是否被实验证明：
是 / 部分证明 / 没有证明

### 为什么这个方法有效
...

### 复现所需关键细节
...

---

## 4. 谱系—主张—证据—机制检查

### 对齐程度
强 / 中 / 弱

### 谱系定位是否准确
...

### 主张是否对应谱系瓶颈
...

### 证据是否验证了该瓶颈
...

### 机制是否解释了性能来源
...

### 比较关系是否支持作者结论
...

### 可能的过度声称
...

### 隐藏条件
...

### 值得借鉴的部分
...

### 不足或风险
...

---

## 5. 阅读建议

### 最值得深读的部分
...

### 可以略读的部分
...

### 对我的研究是否有用
高 / 中 / 低

理由：
...
```
