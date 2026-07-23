# Technical Document QA Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a Codex Skill that reviews pre-publication Word and Confluence technical documents against R1–R11, groups high-volume issues, and returns a Confluence-ready report with a bottom detail table.

**Architecture:** Create a portable Skill under `skills/technical-document-qa`. `SKILL.md` separates deterministic checks from context-aware review. Two references retain the R1–R11 rule map and the Confluence report schema. The Skill suggests changes only and uses reviewer decisions to improve prioritization, not to edit source documents.

**Tech Stack:** Codex Skill Markdown, Word document tooling, Confluence-compatible Markdown/table output, YAML UI metadata.

## Global Constraints

- Use `Documentation_QA_Checklist_Editable.md` as the initial R1–R11 standard.
- Do not modify Word or Confluence source content automatically.
- Group issues by rule, section, and repeated expression; show representative examples instead of one card per occurrence.
- Preserve source locations and make all AI recommendations reviewable.
- Promote a learned term, exception, or rule change only after administrator approval.

---

### Task 1: Scaffold and validate the Skill package

**Files:**
- Create: `skills/technical-document-qa/SKILL.md`
- Create: `skills/technical-document-qa/agents/openai.yaml`
- Create: `skills/technical-document-qa/references/rule-map.md`
- Create: `skills/technical-document-qa/references/confluence-report-schema.md`

**Interfaces:**
- Consumes: Word or Confluence draft content and optional terminology/style references.
- Produces: a structurally valid Skill directory named `technical-document-qa`.

- [ ] **Step 1: Initialize the Skill**

    python /Users/ny/.codex/skills/.system/skill-creator/scripts/init_skill.py technical-document-qa --path skills --resources references --interface 'display_name=Technical Document QA' --interface 'short_description=Group technical-document QA issues by rule and impact.' --interface 'default_prompt=Use $technical-document-qa to review this draft against our R1-R11 documentation standard.'

- [ ] **Step 2: Validate the generated baseline**

    python /Users/ny/.codex/skills/.system/skill-creator/scripts/quick_validate.py skills/technical-document-qa

Expected: `Skill is valid` or equivalent success output.

- [ ] **Step 3: Commit the scaffold**

    git add skills/technical-document-qa
    git commit -m "feat: scaffold technical document QA skill"

### Task 2: Encode R1–R11 and the grouped review workflow

**Files:**
- Create: `skills/technical-document-qa/references/rule-map.md`
- Modify: `skills/technical-document-qa/SKILL.md`

**Interfaces:**
- Consumes: a draft document plus optional banned-term list, terminology, and UI labels.
- Produces: `issue_groups[]` records containing `rule_id`, `locations`, `count`, `representative_example`, `recommendation`, `severity`, and `review_state`.

- [ ] **Step 1: Create `references/rule-map.md` with the required checks**

    | Rule | Deterministic checks | Context checks |
    |---|---|---|
    | R1 | First-use abbreviation and Terminology membership | Meaning consistency and duplicate meanings |
    | R2 | Terminology section, exact columns, non-empty definitions | Coverage of key terms |
    | R3 | Banned-term matches | Suitable replacement in context |
    | R4 | `%`, `°`, and space-before-unit patterns | Consistency for a unit family |
    | R5 | Heading levels and sequence | Heading semantics |
    | R6 | Numbered procedure detection | One action per step and sequencing |
    | R7 | Image/table caption presence | Caption and alt-text usefulness |
    | R8 | Important/Note panel form | Appropriate emphasis and density |
    | R9 | Exact/normally-equivalent term variants | Concept and UI-name consistency |
    | R10 | Imperative step form | Action clarity and ambiguity |
    | R11 | Code-block and inline-code form | Copyability and language selection |

- [ ] **Step 2: Implement the `SKILL.md` workflow**

    1. Identify the source format and retain stable locations: Word heading/paragraph/table index or Confluence heading/table row.
    2. Apply deterministic R1–R11 checks first and label every finding with its exact rule and location.
    3. Apply context review only where deterministic checks cannot decide wording, semantic consistency, procedure clarity, or accessibility quality.
    4. Group findings by rule, repeated expression, and section. Include a count, up to three representative locations, one representative excerpt, and one batch-safe recommendation.
    5. Rank groups by user impact, rule severity, and occurrence count. Put only the top actionable groups in the summary.
    6. Generate a Confluence-ready report. Do not edit the source draft.
    7. Record reviewer approval, rejection, or hold. Use accumulated decisions only to reprioritize alerts or propose a style-guide candidate for administrator approval.

- [ ] **Step 3: Run a grouping acceptance test**

Create a test draft with three `10mm` instances, two undefined abbreviations, and one H4 heading. The expected result has three groups rather than six issue cards, preserves representative locations, and sets the R4 group count to three.

- [ ] **Step 4: Commit the rule map and workflow**

    git add skills/technical-document-qa/SKILL.md skills/technical-document-qa/references/rule-map.md
    git commit -m "feat: add grouped technical document QA workflow"

### Task 3: Define the Confluence report and approval feedback schema

**Files:**
- Create: `skills/technical-document-qa/references/confluence-report-schema.md`
- Modify: `skills/technical-document-qa/SKILL.md`

**Interfaces:**
- Consumes: grouped findings and reviewer decisions.
- Produces: a Confluence-ready page with a summary, grouped analysis, and one bottom detail table.

- [ ] **Step 1: Create `references/confluence-report-schema.md` with this fixed layout**

    # Documentation QA Report: use the exact source-document title

    ## Decision summary
    | Overall status | High-priority groups | Conditional items | Review scope |
    |---|---:|---:|---|

    ## Priority issue groups
    | Priority | Rule(s) | Summary | Occurrences | Representative locations | Batch recommendation |
    |---|---|---|---:|---|---|

    ## Pattern analysis
    | Pattern | Related rule(s) | Count | Likely source | Recommended preventive action |
    |---|---|---:|---|---|

    ## Review detail
    | Rule | Location | Issue group | Count | Representative example | Suggested revision | Reviewer decision | Status |
    |---|---|---|---:|---|---|---|---|

- [ ] **Step 2: Add report-completion checks to `SKILL.md`**

Require a populated decision summary, a priority table limited to actionable groups, a pattern section even when it says `No repeated pattern found`, and the bottom `Review detail` table. Require `Reviewer decision` to remain blank until a person fills it.

- [ ] **Step 3: Verify a report from a deliberately flawed checklist copy**

Use a deliberately flawed copy of the supplied QA checklist. Verify Confluence-compatible Markdown, the four named sections, the detail table last, no source mutation, and no one-finding-per-card layout.

- [ ] **Step 4: Validate and commit**

    python /Users/ny/.codex/skills/.system/skill-creator/scripts/quick_validate.py skills/technical-document-qa
    git add skills/technical-document-qa
    git commit -m "feat: add Confluence QA reporting guidance"

Expected: validator success and a commit containing only the Skill files.
