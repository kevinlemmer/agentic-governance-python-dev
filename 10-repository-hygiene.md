# Repository Hygiene

## Security

### Never commit

- API keys
- Passwords
- Tokens
- Private credentials
- Production secrets
- Personal data

### Configuration examples

Configuration files with secrets must use placeholders. Example:

```bash
# .env.example (safe to commit)
DATABASE_URL=postgresql://user:password@localhost:5432/db
```

### Additional rules

- Never expose server-side provider keys to the browser/client
- Validate all external responses before processing
- Set HTTP timeouts on all outbound requests
- Retry only transient/safe failures
- No arbitrary URL fetching by an LLM or agent
- Tools exposed to an LLM must be explicitly allowlisted
- Do not log sensitive personal data by default
- Security-sensitive changes require additional scrutiny

## Repository cleanliness

The repository should not contain tracked:

- `__pycache__/`, `*.pyc`
- `node_modules/`
- Build artifacts (`dist/`, `build/`, `target/`)
- Temporary files (`*.temp.*`, `*.tmp`)
- Local environment files (`.env`, `.env.local`)
- IDE state (`.vscode/`, `.idea/`, `*.swp`)
- Debug output
- Generated files that are not part of the delivered product

### `.gitignore`

The `.gitignore` file should encode the repository's hygiene rules explicitly.

Typical patterns:

```gitignore
# Environment & secrets
.env
.env.*
!.env.example

# Build artifacts
dist/
build/
node_modules/

# Temporary files
*.temp.*
*.tmp

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS files
.DS_Store
Thumbs.db

# Generated artifacts
analysis-pipeline.*
```

### Before committing

Always run `git status` and `git diff` to verify:

- Only intended files are modified
- No secrets or credentials are present
- No debug statements remain
- No generated or temporary files are staged

## Experimental work

Experimental code (spikes) must be clearly separated from production
architecture.

- A spike answers: "Can this work?"
- Production code answers: "Should we build it this way?"
- A successful spike results in a decision and production implementation.
- Do not allow experimental code to become de facto architecture merely
  because it already exists.

## Observability and error handling

New functionality should consider:

- Failure behavior — what happens when things go wrong?
- Useful error messages — can a developer or user understand the problem?
- Logging — appropriate level, no secrets
- Retry semantics where applicable

Do not add logging that exposes secrets or sensitive data.