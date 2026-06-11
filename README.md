# research-project skill

`research-project` is a Codex skill for pushing an academic research project from vague direction or early idea into concrete experiments, advisor discussion, and paper-story handoff.

It is designed mainly for empirical AI/ML/CV/graphics research projects, where progress depends on repeatedly connecting:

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
-> not-working experiment diagnosis
-> idea variants / faster iteration
-> advisor / senior discussion
-> paper story
-> adversarial self-review
```

## Attribution

Initial version distilled and operationalized from Peng Sida (GitHub: [`pengsida`](https://github.com/pengsida)) and the public repository:

https://github.com/pengsida/learning_research

This skill is an unofficial, paraphrased adaptation. It is not the original author's official skill. The workflow was built from the repository's public ideas about goal-driven research, literature trees, challenge-insight trees, failure-case/root-cause analysis, experiment iteration, advisor meeting preparation, and paper-story self-review.

Keep this attribution visible in future revisions.

## Why This Skill Exists

Many academic skills already cover adjacent tasks:

- search literature
- read one paper deeply
- summarize a paper
- polish manuscript prose
- format citations
- proofread a final draft

The missing layer is often the middle of the research process:

- Is this topic worth doing?
- What is the real failure case?
- Is this an important technical challenge or just a narrow trick?
- Why did the experiment fail?
- What is the next smallest experiment?
- What should I discuss with my advisor?
- Are the current results enough to become a paper?

`research-project` handles that project-control layer. It should not replace paper-reading, citation, manuscript-writing, or file-format skills.

## When To Use

Use this skill when you are planning, starting, diagnosing, or pushing forward a research project.

Typical prompts:

```text
Use research-project to judge whether this topic is worth doing.

I read these papers but cannot form an idea. Help me build a literature tree.

My experiment does not work. Diagnose possible causes and design the next experiments.

I have a failure case. Help me turn it into a root technical challenge and method hypothesis.

I need to prepare a meeting with my advisor. Organize the discussion.

These are my current results. Can this become a paper?
```

## When Not To Use

Use other skills for these tasks:

| Need | Better fit |
|---|---|
| Broad evidence gathering or current source research | `evidence-research` |
| Structured literature search, DOI/PMID/arXiv, citation files | `nature-academic-search` |
| Full-paper reading or bilingual paper companion | `nature-reader` |
| Paper-reading project with PDF/code/Obsidian notes | `paper-flow` |
| Manuscript section drafting or claim-evidence writing | `research-paper-writing`, `nature-writing` |
| English polishing | `nature-polishing` |
| Full paper/report build from materials | `paper-spine` |
| Submission proofreading or Word/PDF operations | `proofread`, `docx`, `pdf` |
| Video/audio evidence | BibiGPT MCP or `bibi` |

## Skill Structure

```text
research-project-skill/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── stage-router.md
│   ├── roadmap-and-topic.md
│   ├── literature-tree.md
│   ├── failure-case-root-cause.md
│   ├── method-design.md
│   ├── experiment-loop.md
│   ├── meeting-prep.md
│   └── paper-story-handoff.md
└── templates/
    ├── project_brief.md
    ├── literature_tree.md
    ├── challenge_insight_tree.md
    ├── experiment_record.md
    ├── not_working_diagnosis.md
    ├── meeting_prep.md
    └── paper_story_map.md
```

## Main Workflow

### 1. Stage diagnosis

If the project status is unclear, the skill first identifies the current stage:

| Stage | Question |
|---|---|
| `field-vision` | What matters in this field? |
| `topic-selection` | Is this topic worth doing now? |
| `literature-tree` | Where does each paper sit in the field? |
| `failure-case` | What fails and why? |
| `method-design` | What method addresses the root cause? |
| `experiment-loop` | What experiment should be run next? |
| `discussion` | What should be discussed with advisor/seniors? |
| `paper-story` | Can current evidence support a paper story? |
| `submission-risk` | What would reviewers reject? |

Output:

```markdown
Stage:
Bottleneck:
Evidence available:
Missing evidence:
Next artifact:
Recommended mode:
```

### 2. Roadmap and topic selection

Used when deciding a direction or project topic.

It asks:

- What is the long-term goal?
- What milestone tasks matter?
- What has the field already solved?
- What important failure cases remain?
- Is the topic important, feasible, differentiated, and timely?

Output:

```markdown
Topic:
Decision: go | revise | park | stop
Why this matters:
Main failure case / challenge:
Novelty space:
Feasibility:
Key risks:
Next evidence to collect:
Next project action:
```

### 3. Literature tree

Used when the user has read papers but cannot organize them into a project.

The skill builds:

- milestone tasks
- representative papers
- pipeline or paradigm timeline
- challenge-insight tree
- remaining failure cases
- roadmap implications

The goal is not paper-by-paper summarization. Every paper should be placed into the field's task, pipeline, challenge, or roadmap.

### 4. Failure case and root cause

Used when the user asks for ideas or has observed failures.

The key transformation is:

```text
observed failure
-> surface cause
-> root technical cause
-> technical challenge
-> method hypothesis
-> discriminating experiment
```

The skill should not invent novelty from nothing. It should first force the idea to be grounded in a real, important, general failure case.

### 5. Method design

Used after a root technical challenge is defined.

It asks:

- Which root cause does the method address?
- Where in the pipeline should the intervention happen?
- Why should this method work?
- Is this a new paradigm, new representation, new module, non-obvious combination, or small trick?
- What simple experiment can validate the core claim?

High-risk warning: if a method is just existing module stacking and cannot explain why it solves the root challenge, it is likely weak as a paper contribution.

### 6. Experiment loop

Used when experiments do not work or iteration is unclear.

The skill separates possible causes:

- code bug
- hyperparameter or training issue
- missing implementation trick
- data issue
- method invalid
- task/topic issue

Then it ranks next experiments by information gain:

1. Distinguish between competing causes.
2. Run cheaply.
3. Remove one exploration variable.
4. Produce interpretable output.
5. Move toward a paper claim or stop decision.

### 7. Meeting prep

Used for advisor, senior, or lab discussion.

Meeting should be organized around questions, not progress reporting.

Output structure:

```markdown
# Meeting Overview
- Project status in <=3 sentences
- Questions to discuss

# Question 1
- Why this matters
- Evidence / experiments
- My current hypothesis
- What feedback I need

# Technical Contribution Review

# Direction Risk Review

# Next Plan

# One Related Paper
```

### 8. Paper-story handoff

Used when the project has enough evidence to test whether it can become a paper.

It creates handoff artifacts for writing skills:

- `story_spine.md`
- `claim_evidence_map.md`
- `figure_table_plan.md`
- `rejection_risk_audit.md`

It does not replace paper-writing skills. After this step, use `research-paper-writing`, `nature-writing`, `nature-polishing`, or `paper-spine`.

## Templates

The `templates/` folder provides reusable Markdown structures:

| Template | Use |
|---|---|
| `project_brief.md` | Project setup and constraints |
| `literature_tree.md` | Organizing papers into tasks, paradigms, and roadmap |
| `challenge_insight_tree.md` | Mapping technical challenges to reusable insights |
| `experiment_record.md` | Recording experiment goal, setting, result, analysis, next step |
| `not_working_diagnosis.md` | Diagnosing failed experiments |
| `meeting_prep.md` | Preparing advisor/senior discussions |
| `paper_story_map.md` | Preparing handoff to writing skills |

## Installation

Clone or install this repository as a Codex skill. For a manual local install:

```powershell
Copy-Item -Recurse . C:\Users\<you>\.codex\skills\research-project
```

Or copy the folder contents into:

```text
C:\Users\<you>\.codex\skills\research-project
```

Then start a new Codex session so the skill registry can pick it up.

## Current Status

This is an initial version.

It currently focuses on:

- stage routing
- topic triage
- literature tree
- failure-case/root-cause analysis
- method design
- experiment diagnosis
- meeting prep
- paper-story handoff

It does not yet include:

- automated literature search scripts
- experiment-log parsers
- integration with lab notebooks
- benchmark-specific templates
- field-specific examples
- evaluation prompts for testing skill behavior

## Future Improvements

Possible next steps:

- Add realistic example prompts and expected outputs.
- Add field-specific variants for CV, graphics, NLP, robotics, and bio/medical empirical research.
- Add a project-state file schema for long-running projects.
- Add a lightweight experiment-log summarizer.
- Add eval cases for topic triage, not-working diagnosis, and meeting prep.
- Add Chinese bilingual examples if the main users work in Chinese.

## License / Reuse Note

No license has been selected yet. Before redistributing broadly, choose an explicit license and re-check compatibility with the source materials you adapted from.

