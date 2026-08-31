# Usage Guide — How to Apply This to Your Project

This guide explains the recommended way to combine the generic governance
export with your project-specific content. It covers three patterns:

1. **Layered directory structure** — keeping generic and project-specific content separate
2. **Scaffolding a project AGENTS.md** — the template you fill in
3. **Override and customization** — when and how to deviate

---

## 1. Recommended directory layout

After copying `governance-export/` into your project, the recommended layout is:

```
your-project/
├── AGENTS.md                       ← Entry point — project-specific + references to governance
│
└── docs/
    ├── governance/                          ← Copied from governance-export/, never edit directly
    │   ├── AGENTS.md                        ← Generic entry point (reference only)
    │   ├── 01-core-principles.md
    │   ├── 02-agent-operating-model.md
    │   ├── 03-test-driven-development.md
    │   ├── 04-git-workflow.md
    │   ├── 05-documentation-standards.md
    │   ├── 06-architecture-and-design-governance.md
    │   ├── 07-quality-and-validation.md
    │   ├── 08-definition-of-done.md
    │   ├── 09-change-management.md
    │   ├── 10-repository-hygiene.md
    │   └── 11-ai-agent-guardrails.md
    │
    ├── ARCHITECTURE.md             ← Project-specific architecture
    ├── DESIGN.md                   ← Project-specific design guide (if frontend)
    ├── ...                          ← Other project-specific docs
    │
    └── decisions/                  ← Project-specific ADRs
        └── 001-<title>.md
```

**Key rule:** Never edit `docs/governance/*.md` directly. These are the generic
template — keeping them untouched means you can diff, update, or re-apply the
template later.

---

## 2. Scaffolding your project AGENTS.md

Your project's `AGENTS.md` at the root is what the agent reads first. It does
two things:

1. **References** the governance files for standard rules (TDD, Git, etc.)
2. **Contains** project-specific content (mission, tech stack, architecture)

### Template

Copy this template and fill in the bracketed `[...]` sections:

```markdown
# [Project Name] — Agent Instructions

## Mission

[One-paragraph description of what this project builds.]

## Project-specific architecture

[High-level architecture description, technology stack, key structural
decisions. Be specific — this is what the agent needs to know before
writing code.]

### Technology stack

[Language, framework, database, tooling — be concrete.]

### Source-of-truth authority chain

When documents, tests, or implementation disagree, resolve in this order:

1. This `AGENTS.md` and active ADRs — project-specific instructions
2. `docs/governance/*.md` — generic governance rules
3. Tests — executable specification
4. Implementation — inferred behavior

### Current project state

[What exists, what is planned, what the agent should know before starting.]

### Non-negotiable project rules

[Project-specific rules that override or supplement the generic governance.
For example: "Do not add authentication", "All distances in meters", etc.]

---

## Governance reference

The governance system is at `docs/governance/`. Do not read every file —
use this table to find what you need:

| Situation | Read |
|-----------|------|
| I need the overall philosophy and golden rule | `docs/governance/01-core-principles.md` |
| I have a task and need the workflow | `docs/governance/02-agent-operating-model.md` |
| I need to write tests / apply TDD | `docs/governance/03-test-driven-development.md` |
| I need to commit, branch, or merge | `docs/governance/04-git-workflow.md` |
| I need to update documentation or write an ADR | `docs/governance/05-documentation-standards.md` |
| I need layer boundaries or provider rules | `docs/governance/06-architecture-and-design-governance.md` |
| I need to run quality checks | `docs/governance/07-quality-and-validation.md` |
| I need to verify a task is done | `docs/governance/08-definition-of-done.md` |
| I need to plan, refactor, or classify a change | `docs/governance/09-change-management.md` |
| I need security or cleanup rules | `docs/governance/10-repository-hygiene.md` |
| I am an AI agent — read this before anything else | `docs/governance/11-ai-agent-guardrails.md` |

---

## Overrides

The generic governance at `docs/governance/` is the default. The project may
override specific sections where the project's needs differ:

| Governance file | Override rule (if any) |
|----------------|------------------------|
| `03-tdd.md` | [e.g., "We use snapshot testing for frontend components — see frontend/TESTING.md"] |
| `06-architecture.md` | [e.g., "This project does not use a layered architecture — see docs/ARCHITECTURE.md"] |
| `07-quality.md` | [e.g., "Run `just check` — no CI pipeline yet"] |

If no override is listed, follow the governance file as written.

---

## Definition of Done

Verify every applicable item from `docs/governance/08-definition-of-done.md`
before marking a task complete.
```

---

## 3. Patterns of usage

### Pattern A: Full governance (recommended)

Adopt all 11 governance files as-is. Your AGENTS.md references them and
adds only project-specific content.

**Good for:** Projects that want a mature engineering culture from day one.

**File ownership:** `docs/governance/` — never touch. Your AGENTS.md and
project-specific docs are the only files you maintain.

### Pattern B: Selective governance

Pick the governance files that apply. Drop files that don't fit (e.g., skip
`06-architecture-and-design-governance.md` if your project has no layered
architecture). Document which files were omitted in your AGENTS.md.

**Good for:** Small experiments, spikes, or projects where certain rigor
levels are disproportionate.

**Risk:** The agent won't have guidance for situations covered by the dropped
files. Accept that consciously.

### Pattern C: Forked governance

Edit the governance files in place to match your project. The files become
project-specific rather than generic.

**Good for:** Projects that will never need to re-apply the template.

**Trade-off:** You lose the ability to pull updates from the generic template.
If you fork, rename the files (e.g., `docs/governance/` → `docs/engineering/`)
to signal they are now project-owned.

---

## 4. When explicit requirements are missing

The governance export makes assumptions that you may need to override:

| Governance assumption | Override in your AGENTS.md |
|-----------------------|---------------------------|
| TDD with RED→GREEN→REFACTOR | "We skip TDD for [specific cases]" or "We use test-after instead" |
| Clean/layered architecture | "This project is a flat script — no layer boundaries" |
| Automated CI/CD | "No CI — manual review only" |
| Conventional Commits | "We use [other format]" |
| ADRs for all architecture decisions | "Decisions documented in GitHub Issues" |
| Separate docs/governance/ directory | "Rules are inlined in AGENTS.md" |

Document every override explicitly. An agent should not have to guess which
parts of the governance apply.

---

## 5. Real-world workflow example

**Starting a new project:**

```
1. git init your-new-project
2. mkdir -p docs/governance
3. cp -r governance-export/* docs/governance/
4. Create AGENTS.md from the template above
   → Fill in mission, tech stack, architecture
   → Set the reference table pointing to docs/governance/
   → List any overrides
5. git add . && git commit -m "chore: initialize project with governance"
```

**Adding a feature:**

```
1. Read AGENTS.md              (project context)
2. Read docs/governance/02.md  (operating model)
3. Follow the workflow          (understand → inspect → plan → RED → GREEN → ...)
```

**Updating the generic governance later:**

```
1. cp -r governance-export/* docs/governance/    (overwrite)
2. git diff docs/governance/                     (review changes)
3. Update AGENTS.md if override references changed
4. git commit -m "chore: update governance template"
```