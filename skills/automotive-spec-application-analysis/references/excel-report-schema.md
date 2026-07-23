# Excel report schema

Create an editable grouped workbook with the following sheets. Keep
confidential source text out of the workbook unless the user explicitly
authorizes it; record citations and concise evidence instead.

| Sheet | Purpose | Minimum fields |
|---|---|---|
| `요약` | Summarize review volume and uncertainty. | Issue count, priority groups, uncertain items, key patterns |
| `문제-스펙 적용맵` | Link each issue to ranked candidates. | Issue ID, defect symptom, candidate rank, document number, revision, section, page, applicability, evidence, follow-up question |
| `우선순위 군집` | Combine repeated issues for review. | Cluster ID, shared symptom/component/condition, issue count, impact, priority |
| `검토-승인` | Capture reviewer-controlled decisions. | Issue ID, candidate rank, reviewer decision, disposition, reason, note, ticket link, review date |
| `패턴 분석` | Track recurrence and review trends. | Period, cluster/criterion, count, approval rate, recurrence rate |

Treat reviewer decision and final disposition as human-maintained fields.
