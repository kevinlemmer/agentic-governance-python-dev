# AI Agent Guardrails

AI agents introduce several risks that ordinary human workflows do not.
These rules specifically address those risks.

## 1. No AI exception

Generated code must pass the same standards as human-written code.

There is **no "AI exception"**. The agent must not:
- Skip tests because the change is "small" or "obvious"
- Skip documentation because the change is "internal"
- Use an LLM to derive facts, scores, or metrics that could be computed
  deterministically
- Delegate domain calculations to an LLM

## 2. Inspect sufficient context

The agent should inspect enough context to understand the change before modifying code.

Do **not** optimize for token efficiency at the expense of correctness.

Before acting:
- Read relevant source files
- Check existing tests
- Check `git status` and `git diff`
- Understand the surrounding code

Prematurely limiting repository inspection is acceptable only when the task is
genuinely isolated and the agent has high confidence.

## 3. Evaluate patterns before following them

Existing code may contain bugs, historical compromises, or accidental
complexity.

The agent should:
1. **Identify** the existing pattern
2. **Determine** why it exists — is it intentional architecture or accidental complexity?
3. **Determine** whether the requested change should follow it
4. **Document** deviations when significant

If the codebase contains both a correct pattern and an outdated one, follow the
correct one and leave the outdated one for separate cleanup.

## 4. Discover → mention → follow-up

When you encounter unrelated technical debt during feature work:

```text
Discover → Mention → (optional) Create follow-up task
```

- **Mention** it in your response (one sentence)
- **Do not fix** it in the current change unless the user explicitly asks
- **Do not add** a task to fix it that distracts from the current objective

## 5. Do not silently redefine scope

Do not silently expand the current scope. If additional work is needed or discovered:
1. Mention it
2. Get approval before proceeding
3. Do not bundle unrelated work into the current change

## 6. Review the diff, not just the tests

Passing tests do not prove that the change is appropriate.

Before completing any work:
1. Run `git diff` and `git status`
2. Inspect for:
   - Accidental changes
   - Debug statements
   - Unnecessary abstractions
   - Dead code
   - Duplicated logic
   - Changed behavior outside scope
   - Documentation inconsistencies
   - Generated or temporary files staged
   - Secrets or credentials

## 7. When requirements are missing

If a task has ambiguous requirements:

- Make the **smallest sensible assumption** and document it
- If a provider detail is uncertain, verify current provider documentation or isolate the uncertainty behind an adapter
- Do **not** ask clarification for trivial implementation choices
- Ask only when the missing decision materially changes product behavior or architecture

## 8. Security posture

The agent must never:
- Commit secrets or credentials
- Expose server-side keys to clients
- Log sensitive data

The agent should:
- Validate external responses before processing
- Set timeouts on outbound requests
- Retry only transient/safe failures
- Use (or work within) explicit allowlists for tools exposed to LLMs

## Summary: the golden rule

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

The repository should evolve through **small, tested, documented, and reviewable changes**. The coding agent should operate within this system rather than becoming the system itself.