---
name: automotive-spec-application-analysis
description: "Analyze automotive defect symptoms against approved specification evidence. Use when mapping defects to applicable specification clauses, conditions, revisions, and supporting pages."
---

# Automotive Spec Application Analysis

Map defect symptoms to evidence-backed specification candidates for automotive
QA/QC review. Produce analysis for a reviewer; do not make a final quality
decision.

## Operating boundaries

- Process confidential specification PDFs and derived data only in the approved
  environment. Do not transmit them to external services.
- Cite the Document number, Revision, Section, and Page for every candidate
  claim. Mark missing evidence instead of inferring it.
- Present candidate applicability and evidence for human approval. Do not
  modify specifications, exception rules, or quality dispositions without that
  approval.

## Input and output

Accept a Defect symptom as the minimum input. Request only the smallest
additional details needed to distinguish applicable candidates, such as part,
vehicle/program, production timing, operating condition, or measurement.

Return `candidate_specifications[]` records with `document_id`, `revision`,
`section`, `page`, `applicability`, `evidence`, `confidence`, and
`open_questions`.

Provide an editable Excel grouped report rather than a separate workbook per
issue. Group repeated issues by their shared symptom, component, condition, or
candidate criterion, and leave reviewer decisions editable.

## Excel report generation

Before generating the workbook, read
[the Excel report schema](references/excel-report-schema.md) and create the
five sheets `요약`, `문제-스펙 적용맵`, `우선순위 군집`, `검토-승인`, and
`패턴 분석` in that order.

- Use the schema's required columns without renaming or omitting them.
- Format every populated data range as a filterable Excel table and freeze the
  header row on every data sheet.
- Assign every issue a stable, unique `Issue ID`. Reuse that ID only for rows
  about the same issue, including its ranked candidates and reviewer feedback.
- Put the page/section citation in every `Evidence` cell as well as in the
  separate `Section` and `Page` columns.
- Keep `Reviewer decision`, `Final disposition`, `Decision reason`, `Reviewer
  note`, `Ticket link`, and `Review date` cells editable. Do not protect,
  formula-fill, or pre-approve them; use data validation for categorical
  reviewer decisions when supported.
- Do not include full confidential source text in the workbook unless the user
  explicitly authorizes it. Use only the minimum evidence excerpt needed for
  review, together with its citation.
- Derive summary and pattern metrics with formulas from the data sheets when
  supported so that reviewer edits flow through to the report.
- Treat `Recommended ranking change` as advisory only. It cannot automatically
  update ranking rules, candidate order, reviewer decision, approval status, or
  final disposition. Require administrator approval before applying it.

## Evidence-first workflow

1. Inventory every PDF by document number and revision; prefer the newest
   applicable revision and retain older revisions only when the problem date
   requires them.
2. Parse the defect symptom into candidate subsystem, component, function,
   observed behavior, and operating condition. Mark unknown fields instead of
   inventing values.
3. Retrieve clauses using symptom terms plus vehicle/program, part/system,
   revision, and stated-applicability filters.
4. Rank at most three candidates. Cite document number, revision, section,
   page, applicability conditions, exclusions, and the matching requirement or
   test condition.
5. Compare the observed symptom with the cited requirement. State `supported`,
   `not supported`, or `insufficient evidence`; never state a final quality
   disposition.
6. Ask follow-up questions only when answers would change the top-three ranking
   or applicability decision.
7. Cluster repeated defects by shared spec clause, component, or condition
   before creating the report.
8. Record human approval, rejection, or hold only as feedback metadata. Treat
   recurring feedback as a ranking or exception candidate requiring
   administrator approval.

## Required output checks

Before delivering a result, confirm that every candidate contains a document
number, revision, section, page, applicability explanation, and quoted or
paraphrased evidence. If any field is unavailable, label the candidate
`Insufficient evidence`; do not infer it.

## References

Read [the specification index contract](references/spec-index-contract.md)
before recording or citing indexed specifications. Read [the Excel report
schema](references/excel-report-schema.md) before creating the grouped report.
