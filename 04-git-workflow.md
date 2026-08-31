# Git Workflow & Versioning

Git history is part of the project's engineering record. A good Git history
should make it possible to understand:

- **What** changed
- **Why** it changed (from the commit message)
- **When** behavior changed
- **Which refactor** preceded a feature
- **Which commit** introduced a regression

Git is therefore **not merely a backup mechanism**.

---

## 1. Branching strategy

For a small-to-medium application developed with an AI agent, use a lightweight
**trunk-based strategy** with short-lived task branches.

```text
main
 │
 ├── feat/property-comparison
 ├── fix/scoring-null-handling
 ├── refactor/provider-interfaces
 ├── test/broadband-provider
 └── docs/architecture-update
```

### Rules

- `main` should always represent a releasable (or at least internally coherent)
  state.
- Branches should have a **single logical purpose**, be **short-lived**, and
  merge frequently.
- Avoid **long-lived feature branches**.
- Avoid **GitFlow-style complexity** unless the project genuinely requires
  release branches, hotfix branches, and multiple maintained versions.
- Always work in dedicated branches and ensure the working tree is clean before
  beginning new tasks.

### Branch naming

```text
feat/<short-description>
fix/<short-description>
refactor/<short-description>
test/<short-description>
docs/<short-description>
chore/<short-description>
perf/<short-description>
```

Use **lowercase kebab-case**. Branch names should describe the logical purpose,
not the implementation detail.

Examples:
- `feat/property-comparison`
- `fix/broadband-query`
- `refactor/provider-factory`
- `test/scoring-boundaries`
- `docs/update-domain-model`

---

## 2. Standard feature lifecycle

### Step 1: Start from clean `main`

```bash
git checkout main
git pull
git checkout -b feat/<feature-name>
```

### Step 2: Implement via TDD

See `03-test-driven-development.md` for the full cycle.

### Step 3: Run quality gates

Before creating any commit, all quality gates must pass (see
`07-quality-and-validation.md`).

### Step 4: Create small, cohesive commits

Stage related files and commit with conventional messages (see §3 below).

### Step 5: Merge into `main`

Once the feature is fully tested and verified:

```bash
git checkout main
git merge --no-ff feat/<feature-name> -m "feat: merge <feature-name> into main"
```

---

## 3. Conventional commits

Use the [Conventional Commits](https://www.conventionalcommits.org/) standard.

```text
<type>(<scope>): <subject>

[optional body]
```

### Allowed types

| Type | Purpose |
|------|---------|
| `feat` | A new user-facing or domain feature |
| `fix` | A bug fix |
| `test` | Adding missing tests or correcting existing tests |
| `refactor` | Code changes that neither fix a bug nor add a feature |
| `docs` | Documentation updates only |
| `chore` | Tooling, dependencies, linters, configuration |
| `perf` | Performance improvement |
| `build` | Build system changes |
| `ci` | CI/CD pipeline or container setup |

### Examples

```
feat: add property comparison endpoint
fix: handle missing transit provider results
refactor: extract provider cache service
test: add scoring boundary cases
docs: document provider fallback behavior
ci: add documentation validation
```

### Optional scopes

May be used where useful:

```
feat(frontend): add property comparison view
fix(broadband): handle empty grid response
```

Do **not** force scopes when they add no useful information.

---

## 4. Commit strategy

### One logical change per commit

**Good:**
```
test: cover broadband coverage edge cases
fix: handle missing broadband grid cells
docs: document broadband provider semantics
```

**Bad:**
```
update stuff
fix things
changes
agent work
```

### Commit size

A commit should answer:

> "What single thing does this commit accomplish?"

Avoid giant commits containing:
- Formatting
- Refactoring
- Features
- Dependency updates
- Documentation
- Unrelated fixes

If an agent produces a large diff, it should consider whether the work
should be split into logical commits.

### Commit health

A commit should ideally:
- Compile (or pass type checks)
- Pass relevant tests
- Represent a coherent state
- Be independently understandable

---

## 5. Git safety rules

The agent must **never perform destructive Git operations without explicit
authorization**.

### Restricted operations

- `git reset --hard`
- `git clean -fd`
- `git push --force`
- `git push --force-with-lease`
- History rewriting (rebase, amend, filter-branch)
- Branch deletion
- Mass checkout / revert

### User changes

An agent must assume that **uncommitted changes may belong to the user or
another process**.

Before modifying a working tree:

```bash
git status
git diff
```

The agent must distinguish:
- Existing user changes
- Changes introduced by the agent

It must **not** overwrite, revert, or "clean up" unrelated modifications.

### Before destructive operations

1. Inspect current status
2. Identify affected changes
3. Explain the operation
4. Obtain approval

### File renames

Always use `git mv` for file renames — never use shell `mv` on tracked files.
This preserves the file's history in Git.

---

## 6. Pull / merge / rebase

Prefer small, current branches.

Before merging or rebasing:

1. Update from the target branch
2. Run relevant tests
3. Inspect conflicts carefully — never resolve conflicts mechanically when
   semantic behavior is involved

After conflict resolution:

```text
tests
↓
lint / type checks
↓
diff review
```

A successful merge is **not** sufficient evidence of correctness.

---

## 7. Pull requests

Every non-trivial change should be reviewable as a coherent unit.

A PR should communicate:

| Aspect | What to cover |
|--------|---------------|
| **What** | What changed? |
| **Why** | Why was the change necessary? |
| **How** | What architectural/implementation approach was used? |
| **Tests** | What tests were added or changed? |
| **Documentation** | Which documentation was updated? |
| **Risks** | What could potentially regress? |