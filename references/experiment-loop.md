# Experiment Loop

Use for experiment planning, not-working diagnosis, and next-experiment selection.

## Experiment Record

Each experiment needs:

- goal: what is being tested
- setting: data, baseline, code change, metric, seed, hyperparameters
- expected result
- observed result
- analysis: why expected and observed differ
- next step

## Diagnosis Categories

When an experiment fails, distinguish:

| Category | Evidence |
|---|---|
| code bug | impossible values, broken sanity check, mismatch with known baseline |
| hyperparameter/training issue | unstable training, underfit/overfit, sensitivity |
| missing implementation trick | baseline gap vs reported method |
| data issue | subset-specific behavior, labels/preprocessing/domain mismatch |
| method invalid | controlled setting contradicts core hypothesis |
| task/topic issue | failure case not important/general, or setting unrealistic |

## Information-Gain Ranking

Rank next experiments by:

1. Distinguishes between competing root causes.
2. Runs cheaply.
3. Removes one exploration variable.
4. Produces interpretable output.
5. Moves toward a paper claim or stop decision.

## Output

```markdown
Current evidence:
Main uncertainty:
Candidate causes:
Next experiment queue:
| Rank | Experiment | Question answered | Expected if H1 | Expected if H2 | Cost | Decision after result |
Decision checkpoint:
```

## Guardrails

- Do not run many-factor experiments when one-factor tests are possible.
- Do not keep tuning if the root hypothesis is untested.
- Do not abandon only because the first experiment fails.
- Do abandon or revise when a root flaw is demonstrated or resources are clearly insufficient.

