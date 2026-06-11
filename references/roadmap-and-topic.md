# Roadmap And Topic Selection

Use for long-term goal planning, field vision, roadmap, and topic triage.

## Field Vision

Build:

| Artifact | Questions |
|---|---|
| `field_vision.md` | Ultimate goal? Current capability? Important unsolved problems? Hot topics? |
| `milestone_papers.md` | Which papers changed the task, pipeline, representation, or benchmark? |
| `pipeline_timeline.md` | How did technical paradigms evolve? |
| `roadmap.md` | Which milestone tasks should be solved next? |

When external evidence is needed, route to `evidence-research` or `nature-academic-search`.

## Topic Triage

Score candidate topics:

| Dimension | Ask |
|---|---|
| Importance | Does it serve a long-term scientific/practical goal? |
| Research space | Is there unsolved space beyond a minor patch? |
| Failure cases | Are failures important, general, and visible? |
| Technical readiness | Can current techniques plausibly move it now? |
| Fit | Are data, compute, engineering, and expertise feasible? |
| Differentiation | Is it clearly different from recent work? |
| Story potential | Could it support a crisp paper claim? |

Decision labels:

- `go`: important, feasible, differentiated, evidence-rich.
- `revise`: promising but scope/challenge/evidence unclear.
- `park`: important but not ready for this year or this team.
- `stop`: low value, solved, too narrow, or no credible route.

## Common Traps

- Doing what is easy rather than what matters.
- Starting because a topic is doable, without importance ranking.
- Tackling a target before technical readiness or personal readiness.
- Following one paper's route instead of the field's roadmap.
- Packaging a simple module combination as novelty.

## Output

```markdown
Topic: ...
Decision: go | revise | park | stop
Why this matters: ...
Main failure case / challenge: ...
Novelty space: ...
Feasibility: ...
Key risks: ...
Next evidence to collect: ...
Next project action: ...
```

