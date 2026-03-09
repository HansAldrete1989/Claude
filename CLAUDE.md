# CLAUDE.md — AI Assistant Guide

This file provides context and conventions for AI assistants (such as Claude Code)
working in this repository.

---

## Repository Overview

- **Name:** Claude
- **Owner:** HansAldrete1989
- **Status:** New / bootstrapping — conventions below should be followed as the project grows.

## Project Structure

```
/                   # Repository root
├── CLAUDE.md       # This file — AI assistant guide
├── src/            # Source code (create as needed)
├── tests/          # Test files
├── docs/           # Documentation
├── scripts/        # Build, deploy, and utility scripts
└── .github/        # GitHub Actions workflows, issue/PR templates
```

Create directories as needed; do not pre-create empty folders.

## Development Workflow

### Branching Strategy

| Branch pattern | Purpose |
|---|---|
| `main` | Stable, production-ready code |
| `claude/<description>-<id>` | Feature branches for AI-assisted work |
| `feature/<description>` | Manual feature branches |
| `fix/<description>` | Bug fix branches |

- Always branch from `main`.
- Use descriptive, kebab-case branch names.
- Delete branches after merging.

### Commit Conventions

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short summary>

<optional body>
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`, `build`

Examples:
- `feat(auth): add JWT token refresh`
- `fix(api): handle null response from /users`
- `docs: update CLAUDE.md with testing guide`

### Pull Requests

- Keep PRs focused — one feature or fix per PR.
- Write a clear title and summary describing **what** and **why**.
- Link related issues.
- Ensure all checks pass before requesting review.

## Code Style & Conventions

### General Rules

- Prefer clarity over cleverness.
- Keep functions small and single-purpose.
- Use meaningful, descriptive names for variables, functions, and files.
- Avoid premature abstraction — wait until a pattern repeats before extracting.
- Do not leave commented-out code in commits.

### File Naming

- Use `kebab-case` for filenames (e.g., `user-service.ts`, `auth-handler.py`).
- Test files: mirror the source file name with a `.test` or `_test` suffix.

## Testing

- Place tests in the `tests/` directory or colocate with source using `.test.*` / `_test.*` suffixes.
- Write tests for all new features and bug fixes.
- Run the full test suite before pushing:
  ```bash
  # Adjust to the project's test runner once established
  npm test        # Node.js
  pytest          # Python
  go test ./...   # Go
  ```

## Dependencies

- Pin dependency versions for reproducible builds.
- Document new dependencies in commit messages (why they were added).
- Audit dependencies periodically for security vulnerabilities.

## Environment Setup

1. Clone the repository.
2. Install dependencies per the project's package manager.
3. Copy `.env.example` to `.env` (when applicable) and fill in local values.
4. Never commit secrets, credentials, or `.env` files.

## AI Assistant Guidelines

When working in this repository, AI assistants should:

1. **Read before writing** — always read existing code before modifying it.
2. **Minimal changes** — only change what is requested; avoid drive-by refactors.
3. **Preserve style** — match the conventions and formatting of surrounding code.
4. **Test your work** — run tests after making changes; do not push broken code.
5. **Commit atomically** — one logical change per commit with a clear message.
6. **Ask when unsure** — if requirements are ambiguous, ask rather than guess.
7. **No secrets** — never commit API keys, tokens, passwords, or .env files.
8. **Explain trade-offs** — when making architectural decisions, document the reasoning.

## Useful Commands

```bash
# Git basics
git status
git diff
git log --oneline -20

# Search the codebase
grep -r "pattern" src/
find . -name "*.ext" -not -path "./.git/*"
```

## Notes

- This CLAUDE.md should be kept up to date as the project evolves.
- When adding a new language, framework, or tool, update the relevant sections above.
