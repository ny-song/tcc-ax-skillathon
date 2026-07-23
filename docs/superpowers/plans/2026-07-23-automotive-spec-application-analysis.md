# Automotive Spec Application Analysis Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a Codex Skill that maps an automotive defect description to evidence-backed candidate specifications and produces an editable Excel review report.

**Architecture:** Create a portable Skill under `skills/automotive-spec-application-analysis`. `SKILL.md` enforces privacy-first retrieval and evidence handling. Two references define the version-aware specification index contract and the Excel report schema. Use the platform PDF and spreadsheet capabilities at execution time; do not bundle a script for PDF parsing.

**Tech Stack:** Codex Skill Markdown, PDF extraction tools, spreadsheet tooling for `.xlsx`, YAML UI metadata.

## Global Constraints

- Process confidential ISO and internal specification PDFs only in the approved environment; do not send source text or derived content to external services.
- Cite document number, revision, section, and page for every candidate specification claim.
- Never make a final quality decision, modify a specification, or change a rule without human approval.
- Accept defect symptom text as the minimum issue input; ask only the smallest set of follow-up questions needed to resolve ambiguity.
- Produce an editable Excel workbook; group high-volume issues rather than emitting one report per issue.

---

### Task 1: Scaffold and validate the Skill package

**Files:**
- Create: `skills/automotive-spec-application-analysis/SKILL.md`
- Create: `skills/automotive-spec-application-analysis/agents/openai.yaml`
- Create: `skills/automotive-spec-application-analysis/references/excel-report-schema.md`
- Create: `skills/automotive-spec-application-analysis/references/spec-index-contract.md`

**Interfaces:**
- Consumes: `docs/superpowers/specs/2026-07-23-spec-intelligence-and-document-qa-design.md`.
- Produces: a structurally valid Skill directory named `automotive-spec-application-analysis`.

- [ ] **Step 1: Initialize the Skill with a reference directory**

    python /Users/ny/.codex/skills/.system/skill-creator/scripts/init_skill.py automotive-spec-application-analysis --path skills --resources references --interface 'display_name=Automotive Spec Analyst' --interface 'short_description=Map defects to applicable specification evidence.' --interface 'default_prompt=Use $automotive-spec-application-analysis to map these defect symptoms to applicable specifications.'

- [ ] **Step 2: Validate the generated baseline**

    python /Users/ny/.codex/skills/.system/skill-creator/scripts/quick_validate.py skills/automotive-spec-application-analysis

Expected: `Skill is valid` or equivalent success output.

- [ ] **Step 3: Commit the scaffold**

    git add skills/automotive-spec-application-analysis
    git commit -m "feat: scaffold automotive spec analysis skill"

### Task 2: Encode evidence-first retrieval and applicability analysis

**Files:**
- Modify: `skills/automotive-spec-application-analysis/SKILL.md`
- Create: `skills/automotive-spec-application-analysis/references/spec-index-contract.md`

**Interfaces:**
- Consumes: approved-environment PDFs plus a defect symptom.
- Produces: `candidate_specifications[]` records containing `document_id`, `revision`, `section`, `page`, `applicability`, `evidence`, `confidence`, and `open_questions`.

- [ ] **Step 1: Write the required output gate in `SKILL.md`**

    ## Required output checks
    Before delivering a result, confirm that every candidate contains a document number, revision, section, page, applicability explanation, and quoted or paraphrased evidence. If any field is unavailable, label the candidate `Insufficient evidence`; do not infer it.

- [ ] **Step 2: Create `references/spec-index-contract.md` with this required metadata table**

    | Field | Required | Use |
    |---|---:|---|
    | Document number | Yes | Stable citation and duplicate detection |
    | Revision | Yes | Revision-aware applicability |
    | Effective date | No | Explain superseded documents |
    | Applicable vehicle/program | Yes when stated | Narrow candidate set |
    | Applicable part/system | Yes when stated | Narrow candidate set |
    | Section and page | Yes | Evidence citation |
    | Test condition/limit | When present | Compare defect against requirement |

- [ ] **Step 3: Implement the `SKILL.md` workflow with these eight imperative steps**

    1. Inventory every PDF by document number and revision; prefer the newest applicable revision and retain older revisions only when the problem date requires them.
    2. Parse the defect symptom into candidate subsystem, component, function, observed behavior, and operating condition. Mark unknown fields instead of inventing values.
    3. Retrieve clauses using symptom terms plus vehicle/program, part/system, revision, and stated-applicability filters.
    4. Rank at most three candidates. Cite document number, revision, section, page, applicability conditions, exclusions, and the matching requirement or test condition.
    5. Compare the observed symptom with the cited requirement. State `supported`, `not supported`, or `insufficient evidence`; never state a final quality disposition.
    6. Ask follow-up questions only when answers would change the top-three ranking or applicability decision.
    7. Cluster repeated defects by shared spec clause, component, or condition before creating the report.
    8. Record human approval, rejection, or hold only as feedback metadata. Treat recurring feedback as a ranking or exception candidate requiring administrator approval.

- [ ] **Step 4: Run a synthetic acceptance test**

Use `Low-temperature start warning lamp illuminates` with two mock clauses having different temperature scopes. The expected output ranks the matching clause, asks for temperature only if missing, and satisfies every Required output check.

- [ ] **Step 5: Commit the workflow and index contract**

    git add skills/automotive-spec-application-analysis/SKILL.md skills/automotive-spec-application-analysis/references/spec-index-contract.md
    git commit -m "feat: add evidence workflow for automotive spec analysis"

### Task 3: Define the editable Excel report and approval feedback loop

**Files:**
- Create: `skills/automotive-spec-application-analysis/references/excel-report-schema.md`
- Modify: `skills/automotive-spec-application-analysis/SKILL.md`

**Interfaces:**
- Consumes: ranked candidates and reviewer decisions.
- Produces: an `.xlsx` report with sheets `요약`, `문제-스펙 적용맵`, `우선순위 군집`, `검토-승인`, and `패턴 분석`.

- [ ] **Step 1: Create `references/excel-report-schema.md` with these columns**

    | Sheet | Required columns |
    |---|---|
    | 문제-스펙 적용맵 | Issue ID, Defect symptom, Candidate rank, Document number, Revision, Section, Page, Applicability, Exclusion, Evidence, Requirement/Test condition, Comparison status, Confidence, Follow-up question |
    | 우선순위 군집 | Cluster ID, Shared clause/component/condition, Issue count, Impact, Priority, Recommended review action |
    | 검토-승인 | Issue ID, Candidate rank, Reviewer decision, Final disposition, Decision reason, Reviewer note, Ticket link, Review date |
    | 패턴 분석 | Period, Cluster/criterion, Count, Approval rate, Reoccurrence rate, Recommended ranking change |

- [ ] **Step 2: Add workbook-generation instructions to `SKILL.md`**

Require a filterable table and frozen header row on every data sheet, a unique `Issue ID`, and an `Evidence` cell containing the page/section citation. Prohibit full confidential source text in the workbook unless the user explicitly authorizes it.

- [ ] **Step 3: Verify a synthetic workbook**

Create a two-issue `.xlsx` report with one shared-clause cluster. Verify the five sheet names, filters, frozen headers, citations, and editable reviewer-decision cells.

- [ ] **Step 4: Validate and commit**

    python /Users/ny/.codex/skills/.system/skill-creator/scripts/quick_validate.py skills/automotive-spec-application-analysis
    git add skills/automotive-spec-application-analysis
    git commit -m "feat: add automotive Excel reporting guidance"

Expected: validator success and a commit containing only the Skill files.
