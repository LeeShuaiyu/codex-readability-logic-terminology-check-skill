---
name: readability-logic-terminology-check
description: Check Chinese academic, technical, or review-style reports for readability, logical order, terminology discipline, definition quality, sample-size adequacy, and whether conclusions exceed evidence. Use when the user asks for 可读性检查, 逻辑检查, 术语检查, 自创词检查, 人话审查, 严格读者审查, agent 自检, CC 审查提示词, or a pre-release audit of methods/results/report text.
---

# Readability Logic Terminology Check

## Goal

Review the text as a strict external reader who has not seen the code, data files, or conversation history. The task is to decide whether the text is understandable, logically ordered, terminologically disciplined, and honest about evidence.

This skill is an audit skill, not a polishing skill. Produce findings first. Do not rewrite the whole document unless the user asks for a rewrite after the audit.

## Required Review Stance

Adopt these assumptions:

- The reader is intelligent and skeptical.
- The reader accepts standard field terms, mathematical notation, and ordinary Chinese.
- The reader rejects project-internal labels, translated English awkwardly forced into Chinese, and undefined shorthand.
- The reader will ask what each number counts, what the denominator is, why the sample was selected, and how a conclusion follows from the sample.
- A text that needs hidden context from a chat, file tree, script name, or variable name has failed.

## Hard Gates

Return `不放行` if any item below appears.

1. Undefined central terms:
   A load-bearing term appears before definition, changes meaning later, or is understandable only from project history.

2. Self-coined or unstable terminology:
   A phrase sounds like an internal label, awkward English translation, or ad hoc category. Examples to challenge hard: `主分析`, `主统计`, `主风险组合`, `综述地图`, `主批次`, `评价参照`, `边界案例`, `证据链` when left undefined.

3. Wrong concept hierarchy:
   A variable, a value of that variable, and an action are placed at the same level. Example: a text defines `claim strength`, then also defines `strong claim language` as if both were peer concepts.

4. Verb-as-concept:
   A heading or glossary entry uses an action such as `进入某集合` as a concept. Replace with a noun-like object, relation, or criterion.

5. Unclear object of study:
   The text does not state what the element is. For literature work, say clearly that the element is a paper, review, preprint, article, or record. Prefer set language such as `论文集合 A` and `A 的元素是论文`.

6. Broken set arithmetic:
   Counts, subsets, denominators, or transitions cannot be followed. The report must show where `377`, `1914`, `2966`, `60`, `40`, `14`, or any key number comes from.

7. Unclear sample selection:
   Final analysis papers are selected, but the selection rule is vague. The reader must know whether selection was exhaustive, random, stratified, purposive, filtered by full-text availability, or targeted for a special evidence type.

8. Evidence overstated for sample size:
   A small or purposively selected sample is used to imply a field-level conclusion. With tens of papers, call it a pilot audit, preliminary pattern, or directional finding. Field-level claims require a large and justified final analysis sample.

9. Cross-domain evidence treated as identical:
   Different disciplines are merged without explaining what counts as evidence in each one. Biomedical wet-lab validation, materials synthesis, chemistry reaction yield, instrument control, simulation, benchmark performance, and literature mining are not equivalent evidence.

10. Review process lacks accountability:
   The text says multiple agents, reviewers, or roles judged the papers, but does not state who/what judged, how disagreement was handled, whether agreement was measured, and what remains unverified.

11. Readability failure:
   A paragraph forces the reader to decode internal labels, file names, variables, or unexplained abbreviations. The reader should not need programming context.

## Preferred Logical Order

Check whether the report follows this order:

1. Research question:
   State the question in ordinary Chinese, then in formal terms if useful.

2. Object and set:
   Define the element and the main paper sets. Example: `令 R 为综述论文集合，P 为原始研究论文集合。`

3. Scope:
   State dates, databases, language limits, fields, and paper types.

4. Search theme structure:
   Explain why the search themes exist. Use a tree when themes are layered:
   `LLM and scientific discovery -> reviews / original studies / direct validation -> disciplines`.

5. Search strings:
   Present exact strings only after the theme structure is clear.

6. Deduplication and screening:
   Define inclusion and exclusion criteria before numbers.

7. Corpus construction:
   Show set sizes and transitions. Every transition needs a rule.

8. Variables:
   Define each coded variable and its values. Keep variables and values separate.

9. Discipline-specific evidence:
   Explain how evidence categories appear in each discipline.

10. Results:
   Report only what the sample can support. Use uncertainty and limitations near the result, not only at the end.

11. Reproducibility:
   List exact retrievable materials. Distinguish `can rerun`, `can inspect`, and `currently incomplete`.

## Terminology Rules

Audit every important term with this checklist:

- Is this a standard term in the field?
- If it is a local term, has it been explicitly introduced as a temporary coding label?
- Is it a noun or measurable relation, rather than an action?
- Does it have a stable definition?
- Does it belong to the same logical level as neighboring terms?
- Does the Chinese sound natural to a scholarly reader?
- Can it be replaced by a clearer ordinary phrase, such as `论文集合`, `最终分析论文`, `全文可读论文`, `排除原因`, `证据类型`, `主张类别`?

Flag these as high-risk wording unless clearly defined:

- `主分析`, `主统计`, `主批次`, `副批次`
- `风险组合`
- `综述地图`
- `评价参照`
- `边界案例`
- `问题相邻`
- `支撑边界`
- `进入主分析`
- `补充` when it means `收集`
- `案例` when it means `论文`

## Definition Quality

A good definition should answer:

- What is the object?
- What are its possible values or subtypes?
- What rule assigns an object to a value?
- What evidence is required?
- What is excluded?
- Who or what makes the judgment?

Reject definitions that use circular wording, hidden examples, or project-local labels.

For coded variables, require a table like:

| 变量 | 取值 | 判定规则 | 例子 | 不能说明什么 |
|---|---|---|---|---|

## Evidence and Sample Size Checks

Require explicit language matching the sample:

- `初步检查` for early small samples.
- `阶段性审计发现` for machine-coded results without agreement statistics.
- `描述性结果` for purposive samples.
- `估计总体比例` only when the sampling design supports it.
- `结论` only when sample size, selection, agreement, and evidence quality justify it.

When the final analysis sample is small, ask:

- Why is this sample sufficient?
- What result would change after adding 100, 200, or 300 papers?
- Is the paper trying to discover a pattern, estimate a prevalence, or write a review?
- Does the text separate pilot work from final analysis?

## Cross-Discipline Evidence Check

For each discipline or task family, ask what counts as evidence:

- Biomedical: wet-lab assay, clinical data, external validation, expert annotation, benchmark.
- Chemistry: synthesis, measured yield, reaction outcome, molecular property assay, computational prediction.
- Materials: synthesized material, measured physical property, microscopy, beamline experiment, simulation.
- Physics or equation discovery: held-out physical system, simulation, real measurement, symbolic recovery.
- Autonomous laboratory or instrument control: real instrument execution, closed-loop experiment, human supervision.
- Literature mining or hypothesis generation: expert review, later literature validation, experimental follow-up, benchmark.

Flag any claim that treats these evidence types as interchangeable.

## Output Format

Use this structure exactly:

**结论**

`放行` or `不放行`.

**必须修改**

List blockers. For each blocker:

- 原文位置:
- 问题:
- 为什么读者会卡住:
- 最短修复:

**建议修改**

List improvements that matter but do not block release.

**术语表审计**

Table:

| 术语 | 状态 | 问题 | 建议 |
|---|---|---|---|

Use statuses:

- `可用`
- `需定义`
- `需替换`
- `逻辑层级错误`
- `样本量不支持`

**集合与数字审计**

Table:

| 数字 | 它数的是什么 | 分母或来源 | 是否可追踪 | 问题 |
|---|---|---|---|---|

**证据强度审计**

State whether each key conclusion is:

- `可作为最终结论`
- `只能作为阶段性发现`
- `只能作为假设`
- `当前不能说`

**给 agent 的复查指令**

End with a short reusable prompt that can be handed to a subagent or CC reviewer.

## Reusable Subagent Prompt

Use this when asking an agent to check a document:

```text
请作为没有读过代码和对话上下文的严格机器学习读者，审查这份文本的可读性、逻辑和术语。

重点检查：
1. 研究对象是否明确。文献研究中，元素是否清楚是论文、综述、预印本或记录。
2. 所有论文集合、子集、分母和数字能否追踪。
3. 检索主题是否有树状结构或逻辑来源，检索式是否在主题结构之后出现。
4. 术语是否为领域共识词。自创词、内部流程词、英文直译词必须标出。
5. 变量和变量取值是否被混为同一层级。
6. 定义是否回答对象、取值、判定规则、排除项、判断者。
7. 不同学科中的证据类型是否被区分。
8. 样本量和抽样方式是否足以支撑结论。
9. 机器或人工审查流程是否说明判断者、分歧处理和一致性指标。
10. 结论是否越过已审计样本。

输出：
结论：放行 / 不放行。
必须修改：逐条列出原文位置、问题、读者为什么会卡住、最短修复。
建议修改：只列会明显提升清晰度或严谨性的项。
术语表审计：列出每个高风险术语的状态和替换建议。
集合与数字审计：列出每个关键数字的来源、分母和是否可追踪。
证据强度审计：说明每个主要结论最多能说到什么程度。
```
