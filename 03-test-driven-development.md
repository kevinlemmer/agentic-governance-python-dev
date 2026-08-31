# Test-Driven Development

TDD is a **first-class engineering requirement**, not an optional quality
enhancement.

## The development loop

```
RED → GREEN → REFACTOR → REPEAT
```

### RED — Write a failing test

1. **Define acceptance criteria** for the new behavior.
2. **Write the smallest test** that captures the new behavior.
3. **Observe the test fail** — run it and verify it fails for the expected
   reason (wrong result, compile/type error, or missing import).
4. **A test that passes before implementation does not guard the intended
   behavior** — it is not yet a valid TDD cycle.

### GREEN — Implement

1. Implement the **minimum production code** necessary to make the test pass.
2. Run the full test suite — all existing tests must still pass (regression
   guard).
3. Do **not** simultaneously:
   - Redesign unrelated code
   - Introduce speculative abstractions
   - Perform broad cleanup
   - Optimize prematurely

The objective is to establish correct behavior.

### REFACTOR — Improve without changing behavior

1. Only after all tests pass:
   - Remove duplication
   - Improve naming
   - Improve structure
   - Extract abstractions
   - Simplify implementation
2. **Do not change test assertions during refactor** — if tests break, the
   refactor changed behavior.
3. Run the tests again after refactoring.

### After the cycle

1. Add integration or contract tests as needed (especially for external
   boundaries).
2. Update documentation.

A test that never observed a RED result **does not qualify as a TDD cycle**.

## Test pyramid

Tests should exist at multiple levels:

```
           E2E
          /   \
       API / Integration
        /           \
       Unit / Domain
```

Most behavior should be protected at the **lowest practical level**.

### Unit / Domain tests

For:
- Domain logic
- Scoring or evaluation
- Transformations
- Deterministic algorithms
- Validation
- Isolated services

Unit tests should be **fast and deterministic**. No network access.

### Integration tests

For:
- Repositories and persistence
- Database interactions
- Provider implementations
- External-service boundaries
- Serialization
- Application/infrastructure integration

### API / Contract tests

For externally observable API behavior:
- Status codes
- Request validation
- Response schemas
- Error behavior
- Important business semantics

### End-to-end tests

Use **selectively** for critical user journeys. E2E tests should not replace
unit and integration tests.

## Test quality

A test must verify **behavior**, not implementation trivia.

### Prefer

```text
given input
  when behavior occurs
  then observable result is correct
```

### Avoid

Tests that merely prove:
- A particular private method exists
- An implementation uses a particular internal variable
- A function calls another function in a specific way (without behavioral
  significance)

### Characteristics of good tests

- **Deterministic** — same input always produces the same outcome
- **Isolated** — independent of other tests
- **Readable** — the intent is clear
- **Fast** where practical
- **Independently understandable** — a reader can understand the test without
  cross-referencing other test files
- **Resistant to irrelevant implementation changes** — refactoring internals
  should not break behavior-verifying tests

## Regression testing

Every bug fix should normally include a regression test.

### Workflow

```text
Bug discovered
       ↓
Write reproducing test
       ↓
Confirm RED
       ↓
Fix
       ↓
Confirm GREEN
```

This prevents the same defect from silently returning.

If CI catches a regression, write a test that reproduces the RED state before
fixing.

## Coverage

Coverage is a **signal, not the goal**.

Prioritize meaningful assertions around domain rules and failure behavior
rather than increasing line coverage mechanically.

## LLM tests

When testing systems that involve an LLM:

- Do **not** test LLM output using exact prose equality
- Prefer schema validation and behavioral assertions:
  - Response conforms to expected structure
  - No unsupported factual claims are introduced
  - Source facts referenced by explanations exist in supplied context
- Use deterministic fixtures for application-level LLM tests