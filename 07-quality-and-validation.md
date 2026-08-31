# Quality and Validation

## CI/CD quality gates

CI should enforce deterministic quality gates. A typical pipeline:

```text
Formatting
    ↓
Lint
    ↓
Type checking
    ↓
Unit tests
    ↓
Integration tests
    ↓
Documentation validation
    ↓
Build
```

Not every project requires every stage, but every enabled stage should have a
**clear purpose**. A green CI pipeline should provide meaningful confidence
that the system works and the engineering standards are met.

## Local validation

The repository should provide **one obvious command** for standard validation.

For example:

```bash
just check
```

This should run the project's canonical checks.

Individual commands may remain available:

```bash
just test
just lint
just typecheck
just docs-check
```

The exact commands must reflect the actual project tooling. Do not duplicate
task runners unnecessarily.

## Static analysis

Static analysis should be **automated** rather than dependent on agent
discipline.

Where applicable, include:

- **Formatter** — enforces consistent code style
- **Linter** — catches common errors and anti-patterns
- **Type checker** — verifies type correctness
- **Dependency checks** — audits for vulnerable or outdated dependencies
- **Security checks** — scans for secrets, vulnerabilities, insecure patterns
- **Documentation checks** — validates ADR structure, doc presence

The agent must run relevant checks after every modification.

## Quality gates workflow

Before marking any change complete:

1. Run the unified validation command (e.g. `just check`)
2. Verify all gates pass
3. If a gate fails:
   - Fix the underlying issue (do not silence the check)
   - Re-run until clean

### Tool-specific rules

- **Formatter:** Run before every commit. Formatting must not be an afterthought.
- **Linter:** Zero warnings policy is ideal. If exceptions are made, document them
  with inline suppressions and a comment explaining why.
- **Type checker:** Run in strict mode if the tool supports it.
- **Tests:** Full suite must pass. No skipped tests without documented reasons.
- **Documentation validation:** At minimum check that the documentation index
  exists and ADRs are well-formed.