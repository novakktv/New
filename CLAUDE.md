# CLAUDE.md

**Last Updated:** 2026-03-12
**Repository:** novakktv/New

## Repository Overview

This is a newly initialized repository with no application code yet. It currently contains only this documentation file. The tech stack, dependencies, and project purpose have not been defined.

### Current Structure

```
New/
├── .git/        # Git version control
└── CLAUDE.md    # This file - AI assistant guide
```

No source code, tests, configuration files, or CI/CD pipelines exist yet.

## Git Workflow

### Branch Naming

All Claude-assisted branches **must** follow this format:
- `claude/<descriptive-name>-<session-id>`

Branches that don't start with `claude/` and end with the session ID will fail to push (403 error).

### Commit Messages

Use conventional commits:

```
<type>(<scope>): <subject>
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

### Pushing Changes

```bash
git push -u origin claude/<branch-name>
```

On network failure, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s). Same retry policy applies to `git fetch` and `git pull`.

## AI Assistant Guidelines

1. **Read before writing** — understand existing code before making changes
2. **Minimize scope** — only change what the task requires
3. **Match existing patterns** — follow conventions already established in the codebase
4. **Keep it simple** — prefer straightforward solutions; don't over-engineer
5. **Security first** — check for injection, XSS, CSRF, auth issues, and sensitive data exposure
6. **Test changes** — write tests for new code; verify existing tests still pass
7. **Document sparingly** — explain *why*, not *what*; code should be self-documenting

## Notes for Future Development

As the project takes shape, update this file with:
- Tech stack and dependencies
- Setup and installation instructions
- How to run tests and linters
- Deployment procedures
- Architecture decisions and key patterns
