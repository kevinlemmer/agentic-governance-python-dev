# Architecture and Design Governance

## Layered architecture

A clean architecture with explicit layer boundaries keeps the system testable,
maintainable, and adaptable.

### Direction of dependencies

All arrows point **inward** toward the domain layer:

```text
Interfaces (HTTP routes, CLI)
        │
        ▼
Application (use cases, DTOs)
        │
        ▼
Domain (models, ports, services, exceptions)
        │
        ▼
Infrastructure (providers, persistence, cache)
```

**Rules:**
- The domain layer knows nothing about HTTP, databases, or external providers
- The application layer orchestrates domain logic and infrastructure calls
- The infrastructure layer implements interfaces/ports defined by the domain
- The interface layer handles protocol concerns (HTTP, CLI) and wires
  dependencies

### Provider abstraction

External systems (APIs, databases, services) should be isolated behind
**stable internal interfaces** (ports).

Consequences:
- The domain/application layer must not depend directly on any specific
  external service
- Every capability should have at least two implementations (real provider +
  mock/test counterpart)
- Provider-specific behavior must not leak into domain logic or unrelated
  application services
- Provider failures are modeled explicitly: success, empty, timeout,
  unavailable, invalid response, partial result

### Facts before interpretation

Preserve external facts separately from:
- Derived metrics
- Scores or ratings
- Personal preference conflicts
- Explanations (e.g. LLM-generated)

### Determinism

Given the same normalized input, configuration version, and formula version,
domain calculations must produce the same result.

### Traceability

Externally-derived results must retain at minimum:
- Source provider
- Capability
- Retrieval timestamp
- External/provider reference where useful
- Quality/status indicator

### Unknown is not false

Do not convert unknown data to zero, false, empty, unavailable, or a
fabricated value. The domain should have explicit states for:
- `available` — provider found evidence
- `unavailable` — provider explicitly says unavailable
- `unknown` — provider did not provide enough evidence
- `error` — provider could not be queried

These states are **distinct** and must not be collapsed.

---

## Design system governance (frontend)

If the project has a user interface:

### Before creating UI

```text
existing component?
       ↓
     yes → reuse
       ↓
     no
       ↓
existing primitive / pattern?
       ↓
     yes → compose
       ↓
     no
       ↓
consider introducing new component
```

A new visual pattern should not be introduced merely because it is convenient.

### Design changes should consider

- Existing components
- Design tokens (colors, spacing, typography)
- Interaction patterns
- Responsive behavior
- Accessibility
- States: loading, error, empty, disabled

### UI independence

Domain models and persistence must not be shaped around one particular UI
design. The frontend consumes stable application DTOs.

---

## Dependency management

Dependencies are **architectural decisions**, not convenience imports.

### Before adding a dependency

1. Check whether the functionality already exists in the project
2. Check existing dependencies
3. Evaluate maintenance status
4. Evaluate bundle/runtime impact (if frontend)
5. Evaluate security implications
6. Evaluate licensing where relevant
7. Determine whether the dependency aligns with the project architecture

### Rules

- Avoid introducing dependencies for trivial functionality
- Dependency upgrades should generally be isolated from unrelated feature work

---

## API contract discipline

Changes to public APIs require explicit consideration of:

- Backward compatibility
- Request schema
- Response schema
- Error semantics
- Validation
- Documentation
- Tests

API contracts should **not** be inferred solely from implementation.

---

## Database changes

Database or schema changes require:

- A migration (the actual schema transition, not manual changes)
- Appropriate tests
- Documentation impact assessment
- Rollback considerations where applicable

Never manually modify schema as a substitute for maintaining migrations.

---

## External provider discipline

External providers should be isolated behind stable internal interfaces.
Provider failures should be modeled explicitly where relevant.

Tests should cover meaningful failure modes:
- Success
- Empty response
- Timeout
- Service unavailable
- Invalid/malformed response
- Partial result