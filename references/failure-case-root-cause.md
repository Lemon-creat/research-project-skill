# Failure Case And Root Cause

Use when the user asks for ideas, cannot find novelty, or has observed failure cases.

## Core Chain

```text
observed failure
-> surface cause
-> root technical cause
-> technical challenge
-> method hypothesis
-> discriminating experiment
```

## Required Evidence

Prefer concrete evidence over prose:

- qualitative failure cases
- quantitative metric breakdown
- baseline and SOTA behavior
- ablation or module output
- data subset where method works vs fails
- visualization of intermediate representation

If evidence is missing, ask for the smallest artifact that exposes the failure.

## Root-Cause Table

```markdown
| Observed failure | Surface cause | Candidate root cause | Evidence for | Evidence against | Test |
|---|---|---|---|---|---|
```

## Candidate Causes

Use as prompts, not as a fixed taxonomy:

- data distribution mismatch
- missing supervision signal
- representation cannot encode needed factor
- pipeline stage loses information
- optimization instability
- objective misaligned with target behavior
- evaluation metric hides subproblem
- baseline implementation/trick missing
- task setting too broad or too narrow

## Guardrails

- Metric drop is not a root cause.
- "Need bigger model/data" is a hypothesis, not a conclusion.
- Do not propose a method until at least one root cause is testable.
- If all causes are untestable, design observability first.

## Output

```markdown
Failure case:
Why it matters:
Surface diagnosis:
Root-cause hypotheses:
Most likely cause:
Discriminating experiment:
Possible method directions:
Stop/revise risk:
```

