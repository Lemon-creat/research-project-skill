# Method Design

Use after a failure case and root technical challenge are defined.

## Design Principle

Design from root cause, not from module shopping.

```text
root technical cause
-> method requirement
-> pipeline-level intervention
-> expected behavior change
-> validation experiment
```

## Method Candidate Table

```markdown
| Candidate | Root cause addressed | Pipeline location | Why it should work | Novelty level | Validation |
|---|---|---|---|---|---|
```

Novelty levels:

1. new task / paradigm / representation
2. new pipeline design
3. novel module in an existing pipeline
4. non-obvious combination
5. small module/trick improvement
6. known module transplanted without new insight

Levels 5-6 are high rejection risk unless the task/data/failure case is very valuable and evidence is strong.

## Checks

- Does the method attack the root cause directly?
- Is the change at the correct pipeline level?
- Can a simple baseline or existing method already solve it?
- Does the method improve target behavior without introducing a worse limitation?
- Can the core claim be validated on a controlled/simple setting first?

## Output

```markdown
Technical challenge:
Method requirement:
Best candidate:
Alternatives:
Innovation risk:
Validation plan:
Implementation notes:
Failure modes to watch:
```

