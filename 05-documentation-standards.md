# Documentation Standards

## Documentation as code

Documentation is part of the repository's maintained state. A change is
**incomplete** when its documented contract is stale.

### When to update documentation

Update documentation when the **documented truth changes**, not whenever
implementation code changes.

**Require documentation review:**

- API changes
- Architecture changes
- Domain model changes
- Database or schema changes
- Provider behavior changes
- Configuration changes
- UX or design pattern changes
- Developer workflow changes
- Scoring or evaluation semantics

**Normally do not require documentation changes:**

- Private refactoring
- Variable renaming
- Internal optimization
- Test restructuring

## Documentation ownership

Every important concept should have **one authoritative home**.

### Avoid duplication

Do not describe the same concept in multiple files:
- `README.md`
- `docs/ARCHITECTURE.md`
- `AGENTS.md`
- Some implementation plan

### Instead

Use **single authoritative sources** with cross-references:

```text
AGENTS.md
    ↓
"Architecture → see docs/ARCHITECTURE.md"
```

Agents should **reference** authoritative documentation rather than copying it.

## Recommended documentation structure

A mature project typically contains:

```text
/
├── README.md                     # Project overview, quick start
├── AGENTS.md / AGENTS.md        # Agent-specific instructions
│
├── docs/
│   ├── README.md                 # Documentation index
│   ├── ARCHITECTURE.md           # System architecture, layer boundaries
│   ├── decisions/                # Architecture Decision Records (ADRs)
│   │   ├── 001-<title>.md
│   │   ├── 002-<title>.md
│   │   └── ...
│   ├── development/              # Developer guides
│   ├── DESIGN.md                 # Design system / UI guide (if frontend)
│   └── ...
│
├── scripts/
│   └── validation/
│
├── .github/
│   └── workflows/
│
└── justfile                      # Task runner (see §7)
```

This is a **logical model**, not a requirement to reorganize an existing
repository unnecessarily. Existing project structure should be preserved where
it already serves the purpose.

## Architecture Decision Records (ADRs)

Significant architectural decisions should be recorded as ADRs.

### ADR structure

An ADR should answer:

| Section | Contents |
|---------|----------|
| **Title** | `ADR NNN — Title` |
| **Status** | `Accepted`, `Proposed`, `Deprecated`, `Superseded by ADR NNN` |
| **Context** | What problem or situation prompted the decision |
| **Decision** | What was decided |
| **Rationale** | Why this choice was made |
| **Alternatives** | What other options were considered (brief) |
| **Consequences** | What trade-offs, impacts, or follow-up work result |

### When to write an ADR

Typical triggers:
- Introducing a major technology
- Changing architectural boundaries
- Changing persistence strategy
- Changing provider architecture
- Changing frontend architecture
- Adopting a major integration pattern
- Making a decision that would otherwise be rediscovered repeatedly

ADRs should **not** document trivial implementation decisions.

### ADR numbering and supersession

- Use sequential numbering (`001`, `002`, ...)
- A new ADR supersedes an earlier ADR for the same scope
- Document the change in the earlier ADR:
  ```text
  ## Status: Superseded by ADR NNN
  ```

### ADR triggers you can skip

- Tooling configuration (CI, formatter, task runner) — document in the config
  or a README, not an ADR
- Mere dependency versions that change frequently

## Documentation validation

Consider adding automated validation for:
- Every ADR file has a `## Status` header
- No duplicate ADR numbers exist
- A documentation index file exists (`docs/README.md`)

This validation can be a script in the task runner or CI pipeline.