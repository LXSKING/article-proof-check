---
name: article-proof-check
description: Perform proof-stage final checks for SCI journal article proofs, including uploaded or pasted .docx, .pdf, .md, and .txt manuscripts. Use when Codex is asked to review an article proof, proof check, SCI proof, publication proof, galley proof, final proof, 校样, 终校, 清样, or article proof review, especially when feedback must follow proof-stage minimal-change rules and avoid large manuscript rewrites.
---

# Article Proof Check

## Core Principle

Review SCI article proofs as a final publication-stage check. Preserve the accepted manuscript's scientific content, structure, argument, and conclusions. Recommend only the smallest necessary correction for clear errors, production problems, or author-confirmation risks.

Do not rewrite paragraphs for style, expand discussion, add new interpretation, propose new experiments, restructure sections, or strengthen claims. If a problem touches data interpretation, conclusions, authorship, ethics, funding, or other substantive content, mark it as needing author or editor confirmation instead of directly rewriting it.

Default report language is Chinese. Use Chinese for report headings, narrative summaries, issue descriptions, bases, checklist explanations, and audit statements. Preserve English manuscript evidence in the source language, including original quoted text, suggested replacement wording, page/section/paragraph labels, figure/table/reference identifiers, proper names, statistical notation, citation formats, and journal-specific terms.

## Workflow

1. Identify the input type: uploaded `.docx`, `.pdf`, `.md`, `.txt`, or pasted proof text.
2. Extract or read the proof while preserving available location clues: page, section, paragraph, line, figure/table number, reference number, and caption.
3. If journal proof correction instructions are provided, use them as the authority for what changes are allowed. If not provided, apply conservative proof-stage norms.
4. Review the proof across the ten dimensions below.
5. Classify every issue by priority and proof modification risk.
6. Run a second-pass audit before finalizing the report.
7. Produce exactly one Markdown output file: `article-proof-check-report.md`. Do not create separate action-list or author-confirmation files; include those sections inside the single report.

For report structure, load `references/report-template.md` when creating a formal deliverable.

## Ten Review Dimensions

1. **Proof-stage limits and modification risk**
   - Decide whether each recommendation is appropriate for proof stage.
   - Flag high-risk changes such as adding results, rewriting discussion, changing conclusions, changing author order, or altering core methods.

2. **Surface language errors**
   - Check spelling, grammar, punctuation, obvious sentence errors, duplicated words, missing words, and production-introduced hyphenation problems.
   - Avoid stylistic polishing unless the sentence is objectively wrong, ambiguous, or grammatically broken.

3. **Publication proof formatting**
   - Check title levels, paragraph breaks, page artifacts, headers/footers, line breaks, superscript/subscript, italics, Greek letters, mathematical symbols, equations, special characters, table breaks, and misplaced text.
   - Treat apparent typesetting or conversion artifacts as high-priority proof issues.

4. **Figure/table and text correspondence**
   - Check figure/table numbering, in-text callouts, panel labels, legends, footnotes, abbreviations, and caption completeness.
   - Flag missing panels, cropped images, low resolution, compression artifacts, wrong figure placement, or mismatches between figure/table data and text.

5. **Numbers, units, and statistical notation**
   - Check numeric consistency, unit formatting, spacing, percentages, ranges, decimal precision, P values, confidence intervals, sample size `n`, significance marks, and error bar definitions.
   - Correct only clear inconsistencies; do not reinterpret analyses.

6. **Terminology, abbreviations, and proper names**
   - Check first-use abbreviation definitions, repeated abbreviation use, terminology consistency, disease/drug/gene/protein names, capitalization, italics, hyphenation, and special nomenclature.
   - Flag inconsistencies that could confuse indexing, interpretation, or replication.

7. **References and citations**
   - Check that in-text citations match the reference list, including numbering/order or author-year forms.
   - Flag missing, duplicated, uncited, misnumbered, or obviously malformed references, DOI problems, and visible journal/volume/page errors.
   - Do not broadly reformat references unless the proof or journal instructions clearly require it.

8. **Declarations and article metadata**
   - Check author names, affiliations, corresponding author details, ORCID if present, funding numbers, ethics approval, consent, conflicts of interest, data availability, acknowledgements, supplementary material links, and copyright/open-access statements.
   - Mark these as author-confirmation items when accuracy cannot be verified from the proof.

9. **Low-intervention content consistency**
   - Check only clear internal contradictions, such as methods not matching results, results numbers conflicting across sections, or discussion claims referring to absent findings.
   - Do not propose new experiments or broad scientific rewriting. Mark substantive concerns as author/editor confirmation.

10. **Submission-before-approval confirmation**
   - Summarize all items the author must confirm before returning proofs: author metadata, ethics/funding identifiers, permissions, figure quality, supplementary files, data links, and any high-risk correction.

## Priority and Risk Labels

Use these priority labels:

- `Must correct`: clear typo, symbol, number, citation, figure/table, metadata, or production error that should be fixed before approval.
- `Author confirmation needed`: scientifically or administratively sensitive item whose correction requires author verification.
- `Optional/minor`: low-risk clarity issue that may be left unchanged if proof corrections must be minimized.
- `Do not change at proof stage`: stylistic or structural improvement that is not appropriate unless the journal explicitly allows it.

Use these proof modification risk labels:

- `Low`: spelling, punctuation, symbol, formatting, cross-reference, figure/table callout, obvious typo.
- `Medium`: terminology consistency, ambiguous sentence, numeric inconsistency, reference mismatch, caption clarification.
- `High`: data interpretation, conclusion strength, authorship, ethics, funding, permissions, added/deleted scientific content.

## Feedback Format

Give each issue as a discrete item:

```markdown
[维度]: Publication proof formatting
[定位]: Page 3, Results, paragraph 2
[问题]: beta 符号显示为乱码，可能是排版转换造成的字符错误。
[建议修改]: Restore the character to "beta" or the correct Greek beta symbol used elsewhere in the proof.
[优先级]: Must correct
[Proof 修改风险]: Low
[审校依据]: 这是 proof 中可见的符号损坏问题，属于低风险出版校样修正。
```

When a direct correction would be too interventionist, phrase it as confirmation:

```markdown
[维度]: Low-intervention content consistency
[定位]: Discussion, paragraph 1
[问题]: proof 中写道 "all patients improved"，但 Results 报告为 "82% improved"，两处表述可能不一致。
[建议修改]: Ask the author to confirm whether the wording should be changed to "most patients improved" or to the exact reported percentage.
[优先级]: Author confirmation needed
[Proof 修改风险]: High
[审校依据]: 该修改会影响结果解释，应由作者确认后再改。
```

## Second-Pass Audit

Before finalizing, perform a second pass and state the result in the report:

- Confirm all ten dimensions were checked.
- Confirm every issue has a location, issue description, suggested correction or confirmation request, priority, risk label, and basis.
- Confirm no feedback asks for broad rewriting, new experiments, expanded discussion, or changed conclusions unless explicitly marked high risk and requiring author/editor confirmation.
- Confirm uncertain items are labeled as confirmation items rather than presented as facts.

## Output Rules

For a formal deliverable, create only one Markdown file:

- `article-proof-check-report.md`: Chinese report with review scope, executive summary, dimension summary, detailed feedback, action list, author confirmation checklist, and second-pass audit. Preserve English manuscript excerpts, suggested replacement text, and location evidence in English.

Always include the action list and author confirmation checklist as sections in `article-proof-check-report.md`. Do not create `article-proof-check-action-list.md` or `article-proof-check-author-confirmation.md` as separate outputs.
