# Excel report schema

Create one editable grouped workbook with the sheets below, in this order:

1. `요약`
2. `문제-스펙 적용맵`
3. `우선순위 군집`
4. `검토-승인`
5. `패턴 분석`

## Required columns

Use the following English column names exactly so reports can be combined and
checked consistently.

| Sheet | Required columns |
|---|---|
| `문제-스펙 적용맵` | Issue ID, Defect symptom, Candidate rank, Document number, Revision, Section, Page, Applicability, Exclusion, Evidence, Requirement/Test condition, Comparison status, Confidence, Follow-up question |
| `우선순위 군집` | Cluster ID, Shared clause/component/condition, Issue count, Impact, Priority, Recommended review action |
| `검토-승인` | Issue ID, Candidate rank, Reviewer decision, Final disposition, Decision reason, Reviewer note, Ticket link, Review date |
| `패턴 분석` | Period, Cluster/criterion, Count, Approval rate, Reoccurrence rate, Recommended ranking change |

The `요약` sheet is a compact reviewer dashboard. At minimum, show issue count,
priority groups, uncertain items, and key patterns. Derive summary values from
the data sheets when the workbook tool supports formulas.

## Field rules

- `Issue ID` is the stable, unique identifier for an issue. Reuse the same ID
  across candidate and review rows; do not assign one ID to two different
  issues. A candidate row is uniquely identified by `Issue ID` plus
  `Candidate rank`.
- `Candidate rank` is an integer from 1 to 3.
- `Evidence` contains a concise quoted or paraphrased finding plus its section
  and page citation, for example `Requirement applies below -10 °C (Section
  4.2, p. 17)`. It does not replace the separate `Section` and `Page` fields.
- `Comparison status` is `supported`, `not supported`, or `insufficient
  evidence`. It is not a final quality disposition.
- `Reviewer decision`, `Final disposition`, `Decision reason`, `Reviewer
  note`, `Ticket link`, and `Review date` are human-maintained feedback fields.
  Keep their cells editable and do not pre-populate an approval.
- `Approval rate` and `Reoccurrence rate` are numeric percentages, not text.
- `Recommended ranking change` is advisory only. It cannot automatically
  update ranking rules, candidate order, reviewer decision, approval status, or
  final disposition. Require administrator approval before applying any
  recommended ranking change.
- Keep full confidential source text out of the workbook unless the user
  explicitly authorizes its inclusion. Store only the minimum evidence excerpt
  needed for review and its citation.

## Workbook behavior

- Format every populated data range as a filterable Excel table.
- Freeze the header row on every data sheet.
- Keep reviewer feedback in the grouped workbook so later pattern analysis can
  use approved, rejected, and held decisions without overwriting candidate
  evidence.
