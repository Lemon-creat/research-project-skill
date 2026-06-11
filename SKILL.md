---
name: research-project
description: >
  Use when the user is planning, starting, diagnosing, or pushing forward an
  academic research project, especially empirical AI/ML/CV/graphics projects.
  Covers long-term goal and roadmap planning, topic selection, literature-tree
  and challenge-insight-tree building, failure-case mining, root technical
  challenge analysis, method design, experiment planning, not-working experiment
  diagnosis, weekly meeting preparation, research notebook review, and handoff
  to paper-writing skills. Do not use for standalone literature search,
  single-paper reading, citation formatting, final manuscript polishing, or
  file-format editing unless those are substeps.
metadata:
  short-description: Push an academic research project from idea to experiments to paper story
---

# Research Project

Use this skill as the project-control layer between literature reading and paper writing.

## Attribution

Initial version distilled and operationalized from Peng Sida (GitHub: `pengsida`) and the public `learning_research` repository: <https://github.com/pengsida/learning_research>. The workflow is based on the repository's ideas about goal-driven research, literature trees, challenge-insight trees, failure-case/root-cause analysis, experiment iteration, advisor meeting preparation, and paper-story self-review. This is an unofficial, paraphrased skill adaptation, not the original author's official skill. Keep this attribution visible in future revisions.

Core loop:

```text
long-term goal
-> field vision / literature tree
-> roadmap / milestone tasks
-> topic selection
-> failure cases
-> root technical challenge
-> method design
-> simple experiment
-> real-data experiment
-> not-work diagnosis
-> idea variants / faster loop
-> discussion for better gradient
-> paper story
-> adversarial self-review
```

## Routing

First classify the user's request by stage. Then load only the matching reference file.

| User need | Mode | Read |
|---|---|---|
| "Which direction/topic should I do?" | roadmap / topic triage | `references/roadmap-and-topic.md` |
| "I read many papers but cannot form an idea" | literature tree | `references/literature-tree.md` |
| "Help me think of an idea" | failure case -> challenge | `references/failure-case-root-cause.md` |
| "My experiment does not work" | experiment diagnosis | `references/experiment-loop.md` |
| "How should I design the method?" | method design | `references/method-design.md` |
| "How do I prepare advisor meeting/slides?" | meeting prep | `references/meeting-prep.md` |
| "Can this become a paper?" | paper story handoff | `references/paper-story-handoff.md` |
| Mixed or unclear project status | stage diagnosis | `references/stage-router.md` |

## Boundaries

Use specialist skills rather than duplicating them:

| Need | Use instead |
|---|---|
| Broad evidence gathering, current facts, direction choice from external sources | `evidence-research` |
| Structured literature search, DOI/PMID/arXiv/citation files | `nature-academic-search` |
| Full-paper reading, bilingual paper companion, figure-aware extraction | `nature-reader` |
| Paper-reading project with PDF/code/Obsidian notes | `paper-flow` |
| Manuscript sections, claim-evidence, reviewer-facing writing | `research-paper-writing`, `nature-writing` |
| Nature-like English polishing | `nature-polishing` |
| Full paper/report build from materials | `paper-spine` |
| Submission proofreading or file-format operations | `proofread`, `docx`, `pdf` |
| Video/audio evidence | BibiGPT MCP or `bibi` |

## Operating Rules

1. Start from project stage, not generic advice.
2. Separate claims, evidence, hypotheses, and next actions.
3. Do not invent citations, experiments, metrics, reviewer comments, or results.
4. Do not directly brainstorm novelty from nothing. Convert "idea" requests into `failure case -> root technical challenge -> method hypothesis`.
5. Treat not-working experiments as normal project input. Diagnose before proposing new methods.
6. Prefer the smallest experiment that distinguishes between competing causes.
7. Keep the student/user as project owner. The assistant supplies structure, critique, options, and next experiments.
8. If paper writing becomes the main task, create a handoff artifact and route to writing skills.

## Default Intake

Ask at most 3 questions only when missing information blocks useful progress. Otherwise infer a stage and proceed.

Minimum useful fields:

- research area / task setting
- current baseline or SOTA
- current goal or desired capability
- observed failure cases or evidence
- experiments already tried
- available constraints: data, compute, time, target venue

## Output Contract

Every response should produce at least one of:

- current stage + bottleneck
- topic triage: go / revise / park / stop
- root-cause hypotheses + discriminating experiments
- method candidates tied to technical causes
- experiment queue ranked by information gain
- meeting-prep outline
- paper-story handoff artifact

Do not end with generic "read more papers" or "try more experiments". Name which papers/evidence to seek or which experiment to run next.

## Templates

Use templates when creating files or when the user asks for a reusable structure:

- `templates/project_brief.md`
- `templates/literature_tree.md`
- `templates/challenge_insight_tree.md`
- `templates/experiment_record.md`
- `templates/not_working_diagnosis.md`
- `templates/meeting_prep.md`
- `templates/paper_story_map.md`
