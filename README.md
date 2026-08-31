# Governance Export — Generic Coding-Agent Governance

> **Purpose:** Reusable, technology-agnostic governance ruleset for agent-assisted
> software development. Extracted from a working production codebase. Suitable as
> the foundation for new projects regardless of technology stack.
>
> Technology-specific instructions (frameworks, libraries, tools) have been removed
> except for **Git**, which is universal to modern software development.

## How to use

**First, read `USAGE_GUIDE.md`** — it explains the recommended patterns,
directory layout, and template for scaffolding your project.

The three-step process is:

1. Copy the entire `governance-export/` directory into your new project as
   `docs/governance/` (or adapt individual files).
2. Create a project-specific `AGENTS.md` that references `docs/governance/`
   for standard rules and contains your project-specific content (mission,
   tech stack, architecture). Use the template in `USAGE_GUIDE.md`.
3. Add project-specific overrides where the generic governance doesn't fit.

### Reference order (read these after USAGE_GUIDE.md)

1. `01-core-principles.md` — the philosophical foundation
2. `02-agent-operating-model.md` — the workflow
3. `03-test-driven-development.md` — the primary engineering discipline
4. `04-git-workflow.md` — Git conventions (keep these as-is)
5. `05-documentation-standards.md` — documentation as code
6. `06-architecture-and-design-governance.md` — structural rules
7. `07-quality-and-validation.md` — quality gates
8. `08-definition-of-done.md` — the completion checklist
9. `09-change-management.md` — how to plan and classify changes
10. `10-repository-hygiene.md` — security and cleanup rules
11. `11-ai-agent-guardrails.md` — AI-agent-specific rules

## Files

| File | Contents |
|---|---|
| `README.md` | This overview — how to use the governance export |
| `USAGE_GUIDE.md` | **Start here** — patterns, directory layout, project scaffolding template |
| `AGENTS.md` | Agent entry point (maps situations to files) |
| `01-core-principles.md` | Source-of-truth hierarchy, guiding principles, purpose |
| `02-agent-operating-model.md` | The task-to-commit workflow (UNDERSTAND→INSPECT→PLAN→...) |
| `03-test-driven-development.md` | TDD (RED→GREEN→REFACTOR), test pyramid, regression testing |
| `04-git-workflow.md` | Branching strategy, conventional commits, Git safety |
| `05-documentation-standards.md` | Documentation as code, ADRs, ownership |
| `06-architecture-and-design-governance.md` | Layered boundaries, provider isolation, design systems |
| `07-quality-and-validation.md` | CI/CD gates, static analysis, local validation |
| `08-definition-of-done.md` | DoD checklist (behavior, tests, quality, docs, hygiene) |
| `09-change-management.md` | Change classification, impact assessment, refactoring |
| `10-repository-hygiene.md` | Security, .gitignore, experimental work, technical debt |
| `11-ai-agent-guardrails.md` | AI-specific rules: no exception, inspect context, discover → mention |