# Readability Logic Terminology Check

Codex skill for strict Chinese academic report review.

This skill checks whether a report is readable to a skeptical reader who has not seen the code, file tree, or previous conversation. It focuses on:

- readable Chinese;
- explicit logical order;
- standard or clearly defined terminology;
- traceable paper sets, denominators, and numbers;
- sample-size limits;
- evidence that matches the strength of each conclusion;
- discipline-specific evidence differences.

## Use In Codex

```text
Use $readability-logic-terminology-check to audit this report.

重点检查：
中文是否能读懂；
研究对象和论文集合是否定义清楚；
每个数字是否有来源和分母；
术语是否是领域共识词；
样本量是否支撑结论；
不同学科中的证据类型是否被区分；
结论是否超过现有证据。
```

## Files

- `SKILL.md`: the actual skill instructions.
- `agents/openai.yaml`: Codex agent interface metadata.

