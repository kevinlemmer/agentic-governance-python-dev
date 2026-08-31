# Definition of Done

A task is complete only when **every applicable item** in this checklist is
verified.

## Functional

- [ ] **Behavior** — acceptance criteria are met. All acceptance criteria are
      explicitly enumerated in the task.
- [ ] **Regression** — existing behavior is preserved (full test suite passes).

## Tests

- [ ] **TDD cycle** — RED→GREEN→REFACTOR cycle was completed for new behavior.
      The RED failure was observed before GREEN implementation.
- [ ] **Coverage** — tests cover new behavior at the appropriate level of the
      test pyramid.
- [ ] **Regression tests** — bug fixes include a reproducing regression test.

## Quality

- [ ] **Lint** — passes
- [ ] **Formatting** — passes
- [ ] **Type checking** — passes
- [ ] **Full test suite** — all tests pass

## Architecture

- [ ] **Boundaries intact** — existing architectural boundaries remain
      respected (layer isolation, interface usage, dependency direction).
- [ ] **New decisions documented** — if the change introduces an architectural
      decision, an ADR is created or existing documentation is updated.

## Documentation

- [ ] **Impact assessed** — documentation was reviewed for staleness.
- [ ] **Affected docs current** — any documentation whose truth changed was
      updated.
- [ ] **Index updated** — if new documentation files were added, the index
      (`docs/README.md` or equivalent) was updated.

## UI / Design (if applicable)

- [ ] **Design compliance** — any frontend change follows the project's design
      system. If a pattern was undocumented, the design guide was extended.
- [ ] **States covered** — loading, error, empty, and edge-case states were
      considered.

## Diff and repo review

- [ ] **Diff review** — `git diff` was reviewed before the final commit. No
      unrelated modifications, no debug statements, no secrets.
- [ ] **Commit hygiene** — logical commit grouping, conventional prefix, no
      mixed concerns.
- [ ] **Repository cleanliness** — `git status` shows only intended changes. No
      generated artifacts, no temporary files, no debugging code, no secrets.

## Integration (if applicable)

- [ ] **CI passes** — if CI is configured, the pipeline is green for the
      relevant branch.
- [ ] **Security** — no secrets committed, no insecure patterns introduced.