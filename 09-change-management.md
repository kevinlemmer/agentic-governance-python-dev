# Change Management

## 1. Change classification

Before implementation, classify the task:

| Type | Description |
|------|-------------|
| **BUG FIX** | Correcting incorrect behavior |
| **FEATURE** | Adding new behavior |
| **REFACTOR** | Changing structure without changing behavior |
| **DOCUMENTATION** | Updating documentation only |
| **TEST** | Adding or correcting tests |
| **CHORE** | Tooling, dependencies, configuration |
| **ARCHITECTURAL CHANGE** | Modifying structural boundaries or patterns |

### Classification influences

The classification determines:

| Aspect | What changes |
|--------|--------------|
| Expected TDD behavior | Bug fix → regression test first; Feature → acceptance test first; Refactor → characterization tests first |
| Documentation requirements | Feature, API, Architecture changes → heavy doc review; Chore, Test → light or none |
| Git branch | `fix/`, `feat/`, `refactor/`, `docs/`, `test/`, `chore/` |
| Commit strategy | Single commit vs. multiple sequenced commits |
| Review scope | Architectural changes need broader impact review |

---

## 2. Change impact assessment

For every non-trivial change, assess:

| Area | Status |
|------|--------|
| Code | Affected / Not affected / Unknown |
| Tests | Affected / Not affected / Unknown |
| Architecture | Affected / Not affected / Unknown |
| API | Affected / Not affected / Unknown |
| Database / Schema | Affected / Not affected / Unknown |
| UX | Affected / Not affected / Unknown |
| Design system | Affected / Not affected / Unknown |
| Documentation | Affected / Not affected / Unknown |
| Dependencies | Affected / Not affected / Unknown |
| Operations | Affected / Not affected / Unknown |

**"Unknown" should trigger investigation** rather than assumption.

---

## 3. Refactoring standard

Refactoring must be treated as a **controlled engineering activity**.

A refactor changes structure without intentionally changing behavior.

### Before refactoring

1. **Identify existing behavior** — what does the current code do?
2. **Identify test coverage** — are existing behaviors protected by tests?
3. **Add missing characterization tests** where necessary — these capture
   current behavior before structural changes
4. **Define the intended structural improvement** — what is the goal?

### The refactoring sequence

```text
characterization tests (if missing)
        ↓
refactor
        ↓
tests (must all still pass)
        ↓
diff review
```

### Refactoring boundaries

Avoid combining into **one change**:
- Feature + large refactor
- Dependency upgrade
- Formatting

Prefer separate commits:
1. Characterization tests (if missing)
2. Refactor
3. Feature

### What refactoring includes

When tests pass:
- Remove duplication
- Improve naming
- Improve structure
- Extract abstractions
- Simplify implementation

All refactoring must **preserve the behavioral contract** established by tests.

---

## 4. Technical debt

Technical debt should be **explicit**.

### When discovered

1. **Discover** — identify the technical debt
2. **Mention** — note it (one sentence) in the current response
3. **Classify** it:
   - Critical
   - High
   - Medium
   - Low
4. **Optionally create a follow-up task** — do not fix it while implementing
   unrelated work

### Rules

- Do **not** automatically fix technical debt while implementing unrelated work
- Prefer a **tracked follow-up** over uncontrolled scope expansion
- Do not silently expand the current scope

---

## 5. Experimental work (spikes)

Experimental code must be clearly separated from production architecture.

A spike answers:

> "Can this work?"

Production code answers:

> "Should we build it this way?"

### Spike lifecycle

```text
finding
↓
evaluation
↓
architectural decision
↓
production implementation
```

Do not allow experimental code to become **de facto architecture** merely
because it already exists.

### Repository hygiene for spikes

A successful spike should result in a decision and implementation — not in
merged experimental code.