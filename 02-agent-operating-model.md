# Agent Operating Model

Every non-trivial task follows this sequence:

```
UNDERSTAND
    ↓
INSPECT
    ↓
PLAN
    ↓
TEST
    ↓
IMPLEMENT
    ↓
VALIDATE
    ↓
DOCUMENT
    ↓
REVIEW
    ↓
COMMIT
```

The agent must **not** jump directly from task description to implementation.

---

## 1. Understand

Determine:

- **Requested behavior** — what should happen?
- **Explicit constraints** — what are the boundaries?
- **Acceptance criteria** — how will we know it's done?
- **Affected subsystem** — what part of the system is involved?
- **Non-goals** — what is explicitly out of scope?

If requirements are ambiguous and the ambiguity affects architecture or
behavioral correctness, **stop and ask**. Do not invent requirements.

## 2. Inspect

Before modifying any code, inspect:

- Relevant source files
- Existing tests
- Related abstractions
- Project documentation (architecture, decisions, design guides)
- Architectural decision records (ADRs)
- Existing components and patterns

**Search before creating.** You should be able to answer:

> "Why does this implementation need to exist rather than reuse something
> already present?"

## 3. Plan

For non-trivial work, produce a short implementation plan containing:

- **Affected areas** — what files, layers, or components will change
- **Intended design** — what approach will be used
- **Tests to be added or modified** — what test coverage is required
- **Documentation impact** — what docs need updating
- **Potential risks** — what could go wrong

Plans should be **proportional to the task**. A one-line bug fix does not
require an architectural design document.

## 4. Test (RED phase)

Write a failing test before implementing new behavior. See
`03-test-driven-development.md` for the full TDD cycle.

## 5. Implement (GREEN phase)

Implement the smallest correct change that makes the test pass.
See `03-test-driven-development.md`.

## 6. Refactor

Improve structure, naming, and separation of concerns without changing
behavioral contracts. Run tests again after refactoring.

## 7. Validate

- Run the full test suite (regression guard)
- Run all static analysis checks (lint, formatting, type checking)
- Run documentation validation

## 8. Document

- Update affected documentation
- If the change introduces or modifies architecture, update or create ADRs
- Ensure `docs/` is current

## 9. Review

- Run `git diff` and `git status`
- Review for accidental changes, debug statements, secrets, dead code
- Verify the diff is cohesive and contains no unrelated modifications

## 10. Commit

Create a cohesive commit with a conventional commit message.
See `04-git-workflow.md`.