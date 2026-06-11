# Stage Router

Use this first when the project status is unclear.

## Stage Map

| Stage | Symptom | Main Question | Next Reference |
|---|---|---|---|
| `field-vision` | User lacks a map of the area | What matters in this field? | `roadmap-and-topic.md` |
| `topic-selection` | User has candidate topics | Is this worth doing now? | `roadmap-and-topic.md` |
| `literature-tree` | User read papers but cannot organize them | Where does each paper sit? | `literature-tree.md` |
| `failure-case` | User has task/baseline but no clear idea | What fails and why? | `failure-case-root-cause.md` |
| `method-design` | User has a technical cause but no solution | What method addresses it? | `method-design.md` |
| `experiment-loop` | Experiments not working or too slow | What should be tested next? | `experiment-loop.md` |
| `discussion` | User needs advisor/senior feedback | What question should be discussed? | `meeting-prep.md` |
| `paper-story` | Results are emerging | What is the paper claim? | `paper-story-handoff.md` |
| `submission-risk` | Draft or story exists | What will reviewers reject? | `paper-story-handoff.md` then writing skills |

## Diagnosis Output

Return:

```markdown
Stage: ...
Bottleneck: ...
Evidence available: ...
Missing evidence: ...
Next artifact: ...
Recommended mode: ...
```

## Guardrails

- No stage? Choose the earliest stage that blocks downstream work.
- Multiple stages? Work on the stage with highest rejection or wasted-time risk.
- Missing data? Ask for the single artifact that unlocks diagnosis: baseline result, failure case, literature list, experiment record, or goal statement.

