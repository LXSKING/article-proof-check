# article-proof-check

[中文](#中文) | [English](#english-readme)

## 中文

`article-proof-check` 是一个用于 SCI 论文 proof 阶段终校的 Codex skill。它面向作者收到期刊 proof、galley proof、校样、清样或 article proof 后的提交前最终检查，重点发现明确错误、出版排版问题、图表/引用/编号问题，以及需要作者确认的高风险信息。

报告默认使用中文；英文论文原句、建议替换句、页码/章节/段落定位、图表编号、参考文献编号、统计符号、引用格式和期刊术语保留英文原文。

## 适用场景

- SCI 论文 proof、galley proof、校样、清样、article proof 的最终检查
- 期刊 proof correction 阶段的最小必要修改建议
- 作者信息、伦理、基金、数据可用性、补充材料和图表质量的提交前确认
- 图表编号、正文引用、参考文献、统计符号、单位和专有名词一致性检查

## 核心原则

- 只建议 proof 阶段允许的最小必要修改。
- 不做大段润色、段落重写、结构调整或讨论扩展。
- 不改变科学结论、结果解释、作者署名、伦理声明或基金信息。
- 对科学解释、结论强度、作者/伦理/基金/数据等敏感问题，标记为作者或编辑确认项。
- 报告标题、叙述、问题描述、审校依据、修改清单和作者确认清单说明默认使用中文。

## 支持输入

- `.docx` proof 文件
- `.pdf` proof 文件
- `.md` 或 `.txt` 文本
- 直接粘贴到对话中的 proof 内容
- proof 文件加期刊 proof correction guidelines

## 十个检查维度

1. Proof 阶段限制与修改风险
2. 语言表层错误
3. 出版校样排版问题
4. 图表与正文对应关系
5. 数值、单位与统计标注
6. 术语、缩写与专有名词一致性
7. 参考文献与正文引用
8. 声明与文章元信息
9. 低干预内容一致性
10. 提交前作者确认项

## 输出规则

正式交付只生成一个 Markdown 文件：

- `article-proof-check-report.md`

该报告是中文 Markdown 审校报告，包含审校范围、问题总览、维度检查结果、逐条反馈、修改清单、作者确认清单和二次核查。英文 manuscript evidence、suggested replacement text 和 location evidence 保留英文原文。

不要单独生成 `article-proof-check-action-list.md` 或 `article-proof-check-author-confirmation.md`。

## 报告结构

```markdown
# Article Proof Check Report

## 审校范围

## 问题总览

## 维度检查结果

## 逐条反馈

## 修改清单

### Must Correct

### Author Confirmation Needed

### Optional/Minor

### Do Not Change at Proof Stage

## 作者确认清单

## 二次核查
```

## 反馈格式示例

```markdown
[维度]: Publication proof formatting
[定位]: Page 3, Results, paragraph 2
[问题]: beta 符号显示为乱码，可能是排版转换造成的字符错误。
[建议修改]: Restore the character to "beta" or the correct Greek beta symbol used elsewhere in the proof.
[优先级]: Must correct
[Proof 修改风险]: Low
[审校依据]: 这是 proof 中可见的符号损坏问题，属于低风险出版校样修正。
```

## 示例提示词

```text
请使用 $article-proof-check 审校这份 SCI 论文 proof 稿。请遵循 proof 阶段最小修改原则，不要做大幅润色或改写。输出一份 Markdown 审校报告。
```

```text
Use $article-proof-check to review the uploaded SCI proof PDF. Please generate one Markdown report and focus on proof-stage minimal corrections only.
```

## 目录结构

```text
article-proof-check/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    └── report-template.md
```

<details id="english-readme">
<summary>English README</summary>

## English

`article-proof-check` is a Codex skill for final SCI article proof review. It is designed for authors checking journal proofs, galley proofs, article proofs, or final page proofs before approval. The skill focuses on clear proof-stage errors, production issues, figure/table and citation consistency, and author-confirmation risks.

The formal report is Chinese by default. English manuscript excerpts, suggested replacement wording, page/section/paragraph location evidence, figure/table/reference identifiers, statistical notation, citation formats, and journal-specific terms remain in English or in the source language.

## Use Cases

- Final checks for SCI article proofs, galley proofs, and page proofs
- Minimal proof-stage correction suggestions
- Confirmation of author metadata, ethics, funding, data availability, supplementary files, and figure quality
- Checks for figure/table numbering, in-text citations, references, statistical notation, units, and terminology consistency

## Core Principle

- Recommend only the smallest necessary proof-stage corrections.
- Do not rewrite paragraphs, restructure the manuscript, expand the discussion, or strengthen claims.
- Do not directly alter scientific conclusions, interpretation, authorship, ethics, funding, or data statements.
- Mark sensitive scientific or administrative items as author/editor confirmation items.
- Use Chinese for report headings, narrative summaries, issue descriptions, bases, action lists, and author confirmation checklist explanations.

## Supported Inputs

- `.docx` proof files
- `.pdf` proof files
- `.md` or `.txt` text files
- Proof text pasted directly into the conversation
- Proof files plus journal proof correction guidelines

## Ten Review Dimensions

1. Proof-stage limits and modification risk
2. Surface language errors
3. Publication proof formatting
4. Figure/table and text correspondence
5. Numbers, units, and statistical notation
6. Terminology, abbreviations, and proper names
7. References and citations
8. Declarations and article metadata
9. Low-intervention content consistency
10. Submission-before-approval confirmation

## Output

The formal deliverable is always one Markdown file:

- `article-proof-check-report.md`

The report is a Chinese Markdown review report. It includes 审校范围, 问题总览, 维度检查结果, 逐条反馈, 修改清单, 作者确认清单, and 二次核查. English manuscript evidence, suggested replacement text, and location evidence remain in English/source language.

Do not create separate `article-proof-check-action-list.md` or `article-proof-check-author-confirmation.md` files.

## Report Structure

```markdown
# Article Proof Check Report

## 审校范围

## 问题总览

## 维度检查结果

## 逐条反馈

## 修改清单

### Must Correct

### Author Confirmation Needed

### Optional/Minor

### Do Not Change at Proof Stage

## 作者确认清单

## 二次核查
```

## Feedback Format Example

```markdown
[维度]: Publication proof formatting
[定位]: Page 3, Results, paragraph 2
[问题]: beta 符号显示为乱码，可能是排版转换造成的字符错误。
[建议修改]: Restore the character to "beta" or the correct Greek beta symbol used elsewhere in the proof.
[优先级]: Must correct
[Proof 修改风险]: Low
[审校依据]: 这是 proof 中可见的符号损坏问题，属于低风险出版校样修正。
```

## Example Prompts

```text
Use $article-proof-check to review the uploaded SCI proof PDF. Please generate one Markdown report and focus on proof-stage minimal corrections only.
```

```text
Use $article-proof-check to review this proof according to the attached journal proof correction instructions. Please mark any high-risk changes that may require editor approval.
```

## Directory Structure

```text
article-proof-check/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    └── report-template.md
```

</details>
