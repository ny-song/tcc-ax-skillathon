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

Provide an editable Excel grouped report rather than a separate workbook per
issue. Group repeated issues by their shared symptom, component, condition, or
candidate criterion, and leave reviewer decisions editable.

## References

Read [the specification index contract](references/spec-index-contract.md)
before recording or citing indexed specifications. Read [the Excel report
schema](references/excel-report-schema.md) before creating the grouped report.
