# Core Principles

## Purpose

This document defines the engineering practices expected from a professional,
agent-assisted software repository.

It is deliberately separated from project-specific architecture and product
documentation.

- **Product documentation** defines *what the system is*.
- **This standard** defines *how the system is changed*.

## Guiding priorities

The repository should optimize for:

- **Correctness** over speed
- **Tests** over assumptions
- **Small, reviewable changes** over large transformations
- **Existing architecture** over speculative abstractions
- **Explicit decisions** over implicit behavior
- **Reproducibility** over agent convenience
- **Traceability** over cleverness
- **Documentation** as part of the product
- **Automation** of deterministic checks
- **Human approval** for irreversible or high-impact operations

## AI agent role

An AI coding agent is treated as a **highly capable development tool**, not as an
autonomous authority.

The agent may:
- Implement
- Test
- Refactor
- Investigate
- Document

The agent must **not**:
- Silently redefine requirements
- Silently change architecture
- Silently change product behavior
- Silently change engineering policy

## Source-of-truth hierarchy

The repository must have an explicit hierarchy of authority for resolving
conflicts when documents, tests, or implementation disagree.

### Recommended order (higher beats lower)

| Priority | Source | Notes |
|----------|--------|-------|
| 1 | Explicit user/task requirements | The task at hand |
| 2 | Accepted architectural/product decisions | ADRs and design decisions |
| 3 | Existing project documentation | Maintained docs |
| 4 | Existing automated tests | Executable specification |
| 5 | Existing implementation | Inferred behavior, not authoritative |
| 6 | Agent inference | Last resort, lowest authority |

### Rules for resolving conflicts

1. **Identify the conflict explicitly** — do not silently choose one source.
2. **Determine which source is authoritative** according to the hierarchy.
3. **Do not modify tests to make an implementation pass** unless the expected
   behavior itself has changed.
4. **Surface the discrepancy** rather than rationalizing it — if documentation
   says one thing and tests enforce another, that is a bug in documentation
   or a planned behavior change.

## Key distinction: facts vs. interpretation

External systems supply factual observations. Application/domain logic
normalizes those observations and calculates derived metrics, scores, or
evaluations. An LLM may orchestrate semantic processing and explain results,
but it must **never** be the source of truth for factual data or numeric scoring.

## The golden rule

Always prefer:

```text
understand existing system
        ↓
reuse existing solution
        ↓
write test
        ↓
make smallest correct change
        ↓
validate
        ↓
document changed truth
        ↓
produce clean Git history
```

over:

```text
invent solution
        ↓
write lots of code
        ↓
make tests pass
        ↓
rewrite documentation afterwards
```

The repository should evolve through **small, tested, documented, and
reviewable changes**.