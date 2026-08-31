# Project Governance Reference

This file is your entry point to the project's governance system. It does not
duplicate the detailed rules — it tells you **which document to read** for each
situation.

**Start here.** When you need a rule, look it up in the table below and read
the referenced file.

---

## Quick reference

### When to read what

| Situation | Read this |
|-----------|-----------|
| I need to understand the overall philosophy and priorities | `01-core-principles.md` |
| I have a task and need to know the workflow from start to finish | `02-agent-operating-model.md` |
| I need to write tests or apply TDD (RED→GREEN→REFACTOR) | `03-test-driven-development.md` |
| I need to commit, branch, or merge | `04-git-workflow.md` |
| I need to update documentation or create an ADR | `05-documentation-standards.md` |
| I need to understand layer boundaries or add an external provider | `06-architecture-and-design-governance.md` |
| I need to run quality checks or set up CI | `07-quality-and-validation.md` |
| I need to verify a task is complete | `08-definition-of-done.md` |
| I need to classify a change, assess impact, or refactor safely | `09-change-management.md` |
| I need to know security rules or what to put in `.gitignore` | `10-repository-hygiene.md` |
| I need AI-agent-specific guardrails and golden rules | `11-ai-agent-guardrails.md` |

### Quick decision tree

```
Task assigned?
  → Read 02-agent-operating-model.md for the workflow

Writing code?
  → Read 03-test-driven-development.md for TDD
  → Read 06-architecture-and-design-governance.md for structural rules

Making a Git change?
  → Read 04-git-workflow.md for commit/branch conventions
  → Read 10-repository-hygiene.md for security checks

Updating documentation?
  → Read 05-documentation-standards.md for ADRs and docs rules

Setting up quality enforcement?
  → Read 07-quality-and-validation.md for CI/gates

Checking if you're done?
  → Read 08-definition-of-done.md for the checklist

Refactoring or planning a large change?
  → Read 09-change-management.md for impact assessment

Using an AI coding agent?
  → Read 11-ai-agent-guardrails.md for agent-specific rules

Philosophical confusion?
  → Read 01-core-principles.md for the golden rule
```

---

## File catalog

### `01-core-principles.md`

**Purpose:** Foundational philosophy — guiding priorities, source-of-truth
hierarchy, the golden rule.

**Read first if:** You are onboarding to the project or need to resolve a
conflict between documentation, tests, and implementation.

**Key concepts:**
- Source-of-truth authority chain (user requirements → ADRs → docs → tests → implementation)
- Facts before interpretation
- The golden rule: understand → reuse → test → implement → validate → document → commit

---

### `02-agent-operating-model.md`

**Purpose:** The complete workflow from receiving a task to committing the
result.

**Read if:** You have a task and need to know the expected sequence of steps.

**Key concepts:**
- UNDERSTAND → INSPECT → PLAN → TEST → IMPLEMENT → VALIDATE → DOCUMENT → REVIEW → COMMIT
- How to determine acceptance criteria, affected areas, and non-goals
- How to produce a proportional implementation plan

---

### `03-test-driven-development.md`

**Purpose:** The TDD discipline — RED→GREEN→REFACTOR cycle, test pyramid,
regression testing, test quality standards.

**Read if:** You are about to write or modify code that should be tested.

**Key concepts:**
- RED: write failing test, observe failure before implementing
- GREEN: minimum code to pass, full suite regression guard
- REFACTOR: improve structure without changing behavior
- Test pyramid: most tests at the lowest practical level
- Regression tests for every bug fix

---

### `04-git-workflow.md`

**Purpose:** Git branching strategy, conventional commits, commit hygiene, Git
safety rules, pull request guidance.

**Read if:** You need to create a branch, make a commit, merge, or perform any
Git operation.

**Key concepts:**
- Trunk-based development with short-lived task branches
- Branch naming: `feat/`, `fix/`, `refactor/`, `test/`, `docs/`, `chore/`, `perf/`
- Conventional Commits: `type(scope): subject`
- One logical change per commit
- Git safety: no destructive operations without authorization
- Use `git mv` for file renames

---

### `05-documentation-standards.md`

**Purpose:** Documentation as code, single authoritative home rule, ADR
structure and triggers, documentation validation.

**Read if:** You need to update documentation, create or update an ADR, or
assess whether a change requires documentation work.

**Key concepts:**
- Update docs when the documented truth changes, not when implementation changes
- Every concept has one authoritative home — cross-reference instead of copy
- ADR format: Status, Context, Decision, Rationale, Alternatives, Consequences
- When to write an ADR (major technology, boundary changes, persistence changes)

---

### `06-architecture-and-design-governance.md`

**Purpose:** Layer boundaries, provider abstraction, dependency management, API
contract discipline, design system governance.

**Read if:** You are adding a new component, external provider, dependency, or
API endpoint; or modifying architectural boundaries.

**Key concepts:**
- Clean architecture: dependencies point inward toward domain
- Provider isolation behind stable interfaces (ports)
- Facts before interpretation, determinism, traceability
- Unknown is not false — distinct states for available/unavailable/unknown/error
- UI independence: domain models are not shaped around a specific UI

---

### `07-quality-and-validation.md`

**Purpose:** CI/CD quality gates, local validation command, static analysis
rules.

**Read if:** You need to run quality checks, set up CI, or enforce engineering
standards automatically.

**Key concepts:**
- One unified validation command (`just check` or equivalent)
- Pipeline: formatting → lint → type check → unit tests → integration → docs → build
- Static analysis should be automated, not dependent on agent discipline
- Formatter before every commit, zero-warning linter policy

---

### `08-definition-of-done.md`

**Purpose:** The completion checklist — functional, tests, quality, architecture,
documentation, UI, diff review, commit hygiene, repository cleanliness.

**Read if:** You believe a task is finished and want to verify completeness
before marking it done.

**Key concepts:**
- 8-area checklist covering all dimensions of completeness
- Every item must be verified, not assumed
- Security and CI checks as final gates

---

### `09-change-management.md`

**Purpose:** Change classification (bug/feature/refactor/docs/etc.), change
impact assessment (10 dimensions), refactoring standard, technical debt
handling, spike/experimental work rules.

**Read if:** You are planning a non-trivial change, refactoring, or
investigating experimental approaches.

**Key concepts:**
- Classification determines TDD approach, documentation needs, branch name
- Impact assessment: code, tests, architecture, API, DB, UX, design, docs, deps, ops
- Refactoring: characterization tests first, separate commits for refactor vs feature
- Technical debt: discover → mention → classify → optional follow-up task
- Spikes answer "can this work?" — production code answers "should we build it this way?"

---

### `10-repository-hygiene.md`

**Purpose:** Security rules, `.gitignore` patterns, cleanliness standards,
observability and error handling.

**Read if:** You need to know what not to commit, how to configure
`.gitignore`, or how to handle security-sensitive changes.

**Key concepts:**
- Never commit: API keys, passwords, tokens, credentials, personal data
- Configuration examples use placeholders
- `.gitignore` encodes hygiene rules explicitly
- `git status` and `git diff` before every commit
- Error handling: failure behavior, useful messages, logging without secrets

---

### `11-ai-agent-guardrails.md`

**Purpose:** AI-agent-specific rules — no AI exception, inspect sufficient
context, evaluate patterns before following, discover→mention→follow-up,
review the diff, golden rule summary.

**Read if:** You are an AI coding agent operating on this project (read this
first and re-read it periodically).

**Key concepts:**
- No AI exception: generated code passes the same standards as human code
- Inspect enough context before modifying (don't optimize for token efficiency)
- Evaluate existing patterns: is it intentional architecture or accidental complexity?
- Discover → mention → follow-up for unrelated technical debt
- Do not silently expand scope
- Review the diff, not just the tests
- The golden rule: the agent operates within the system, not as the system itself

---

## How files relate

```text
01-core-principles.md  ──────────────── foundation for everything
                                              │
                    ┌─────────────────────────┼─────────────────────────┐
                    │                         │                         │
          02-agent-operating-model.md   03-tdd.md               11-guardrails.md
           (the workflow)                (the method)            (agent rules)
                    │                         │
                    ▼                         ▼
     ┌──────────┬───┴───┬──────────┐   ┌─────┴──────┐
     │          │       │          │   │            │
04-git.md  05-docs.md  07-quality.md  09-change.md  08-dod.md
(commit)   (document)  (validate)     (plan/refactor) (verify)
     │          │       │
     └──────────┴───────┴──────────┐
                                   ▼
                        06-architecture.md
                        (structural rules)
                                   │
                                   ▼
                        10-hygiene.md
                        (security/cleanliness)
```

Start with the leftmost file that matches your current activity. Read
`01-core-principles.md` once when onboarding. Refer to the others as needed.