# Specification index contract

Store only approved-environment metadata needed to retrieve, rank, and cite a
specification. Preserve the source PDF and its derived data in the approved
environment.

| Field | Required | Use |
|---|---:|---|
| Document number | Yes | Stable citation and duplicate detection |
| Revision | Yes | Revision-aware applicability |
| Effective date | No | Explain superseded documents |
| Applicable vehicle/program | Yes when stated | Narrow candidate set |
| Applicable part/system | Yes when stated | Narrow candidate set |
| Section and page | Yes | Evidence citation |
| Test condition/limit | When present | Compare defect against requirement |

Do not treat an incomplete record as proof of applicability; label the result
`Insufficient evidence`.
