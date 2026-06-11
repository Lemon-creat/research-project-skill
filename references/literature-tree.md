# Literature Tree

Use when papers have been read but the project lacks structure.

## Three-Level Paper Reading

For each paper, capture:

1. Technical details: task, input/output, assumptions, pipeline, code-level details if needed.
2. Problem logic: what problem it solves, why its technique should help, where improvement comes from.
3. Literature-tree role: milestone or follow-up, limitations, failure cases, and whether it changes the roadmap.

## Two Trees

### Novelty Tree

Group papers by:

- task setting
- input/output shift
- benchmark/data shift
- pipeline paradigm
- representation/modeling choice
- evaluation or application contribution

### Challenge-Insight Tree

Group papers by:

- technical challenge
- root cause they address
- insight or technique used
- evidence that the technique works
- remaining failure cases

## Output

```markdown
# Literature Tree

## Field Goal

## Milestone Tasks
| Task | Why important | Representative papers | Open failure cases |

## Pipeline / Paradigm Timeline
| Period | Milestone | Core idea | What it solved | What remains |

## Challenge-Insight Tree
| Challenge | Root cause | Useful insights | Papers | Remaining gaps |

## Roadmap Implications
- Update milestone tasks:
- Candidate project topics:
- Papers to read next:
```

## Guardrails

- Do not summarize paper-by-paper only.
- Every paper must be placed in relation to a task, pipeline, challenge, or roadmap.
- Limitations matter only if they imply a useful failure case or topic.

