# CLAUDE.md - AI Assistant Guide

**Last Updated:** 2026-01-25
**Repository:** novakktv/New

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflows](#development-workflows)
4. [Coding Conventions](#coding-conventions)
5. [AI Assistant Guidelines](#ai-assistant-guidelines)
6. [Testing Strategy](#testing-strategy)
7. [Git Workflow](#git-workflow)
8. [Common Tasks](#common-tasks)
9. [Troubleshooting](#troubleshooting)

---

## Repository Overview

### Purpose

**Status:** This repository is newly initialized and awaiting project setup.

**Next Steps - Update this section with:**
- Project description and goals
- Target audience
- Key features and functionality
- Tech stack and dependencies

### Quick Start
```bash
# Clone the repository
git clone <repository-url>
cd New

# Install dependencies (update based on actual tech stack)
# npm install
# pip install -r requirements.txt
# etc.

# Run development environment
# npm run dev
# python manage.py runserver
# etc.
```

---

## Codebase Structure

### Directory Layout

**Current State (Initialized Repository):**

```
New/
├── .git/                  # Git version control
└── CLAUDE.md              # This file - AI assistant guide
```

**Recommended Structure (to be created as project develops):**

```
New/
├── .git/                  # Git version control
├── src/                   # Source code
├── tests/                 # Test files
├── docs/                  # Documentation
├── config/                # Configuration files
└── CLAUDE.md              # AI assistant guide
```

### Key Directories

**Current:** No source directories exist yet.

**Recommended directories to create:**
- `/src` - Main application code
- `/tests` - Unit, integration, and e2e tests
- `/docs` - Additional documentation
- `/config` - Configuration files for different environments

### Important Files

**Current Files:**
- `CLAUDE.md` - AI assistant guide (this file)

**Files to add based on tech stack:**
- Configuration files (package.json, requirements.txt, etc.)
- Build configurations
- Environment files (.env.example)
- CI/CD pipelines (.github/workflows/)
- README.md - Project documentation for humans

---

## Development Workflows

### Setting Up Development Environment

**To be defined based on tech stack:**

1. Prerequisites (languages, tools, versions)
2. Installation steps
3. Environment configuration
4. Database setup (if applicable)
5. External service dependencies

### Making Changes

1. **Create a feature branch:**
   ```bash
   git checkout -b claude/<descriptive-name>-<session-id>
   ```

2. **Make your changes:**
   - Follow coding conventions (see below)
   - Write/update tests
   - Update documentation

3. **Test your changes:**
   - Run unit tests
   - Run integration tests
   - Manual testing if needed

4. **Commit and push:**
   ```bash
   git add .
   git commit -m "Descriptive commit message"
   git push -u origin claude/<branch-name>
   ```

### Code Review Process

**To be defined:**
- PR creation guidelines
- Review checklist
- Approval requirements
- Merge strategies

---

## Coding Conventions

### General Principles

1. **Readability First:** Write code that's easy to understand
2. **DRY (Don't Repeat Yourself):** Avoid code duplication
3. **KISS (Keep It Simple, Stupid):** Prefer simple solutions
4. **YAGNI (You Aren't Gonna Need It):** Don't add features prematurely

### Language-Specific Conventions

**To be defined based on tech stack:**

#### JavaScript/TypeScript
- Use ESLint/Prettier configurations
- Prefer const over let, avoid var
- Use async/await over raw promises
- Document complex functions with JSDoc

#### Python
- Follow PEP 8 style guide
- Use type hints for function signatures
- Docstrings for all public functions/classes
- Use Black for formatting

#### Other Languages
Add conventions as needed for your stack

### Naming Conventions

**Variables:**
- camelCase for JavaScript/TypeScript
- snake_case for Python
- Descriptive names that explain purpose

**Functions:**
- Verb + noun pattern (e.g., getUserData, calculateTotal)
- camelCase for JavaScript/TypeScript
- snake_case for Python

**Classes:**
- PascalCase for all languages
- Singular nouns (e.g., User, OrderProcessor)

**Files:**
- Match the main export/class name
- Use appropriate extensions

**Constants:**
- UPPER_SNAKE_CASE for all languages
- Group related constants

### Comments and Documentation

1. **Code Comments:**
   - Explain WHY, not WHAT (code should be self-documenting for WHAT)
   - Update comments when code changes
   - Remove obsolete comments

2. **Function Documentation:**
   - Document all public APIs
   - Include parameters, return values, and exceptions
   - Provide usage examples for complex functions

3. **Inline Documentation:**
   - Use for complex algorithms
   - Explain business logic
   - Note gotchas and edge cases

---

## AI Assistant Guidelines

### Core Responsibilities

When working on this codebase, AI assistants should:

1. **Analyze Before Acting:**
   - Read existing code before making changes
   - Understand the current architecture and patterns
   - Check for similar implementations elsewhere

2. **Maintain Consistency:**
   - Follow established patterns in the codebase
   - Match existing code style and conventions
   - Use the same libraries/frameworks already in use

3. **Minimize Scope:**
   - Only change what's necessary for the task
   - Avoid refactoring unrelated code
   - Don't add features that weren't requested

4. **Document Changes:**
   - Write clear commit messages
   - Update relevant documentation
   - Add comments for complex logic

### Task-Specific Guidelines

#### Bug Fixes
1. Identify the root cause before fixing
2. Write a test that reproduces the bug
3. Fix the bug with minimal changes
4. Verify the test passes
5. Check for similar bugs elsewhere

#### New Features
1. Understand the requirements fully
2. Check if similar features exist
3. Plan the implementation approach
4. Implement with tests
5. Update documentation

#### Refactoring
1. Only refactor when explicitly requested
2. Maintain existing behavior
3. Keep changes focused and incremental
4. Ensure all tests still pass
5. Update documentation if public APIs change

#### Code Review
1. Check for security vulnerabilities
2. Verify test coverage
3. Ensure documentation is updated
4. Look for performance issues
5. Validate error handling

### Security Considerations

Always check for:
- SQL injection vulnerabilities
- XSS (Cross-Site Scripting) vulnerabilities
- CSRF (Cross-Site Request Forgery) protection
- Authentication and authorization issues
- Sensitive data exposure
- Insecure dependencies
- Command injection risks
- Path traversal vulnerabilities

### Performance Considerations

Be mindful of:
- Database query efficiency (N+1 queries, missing indexes)
- Memory leaks and resource cleanup
- Caching opportunities
- Algorithm complexity
- Bundle size (for frontend)

### Testing Requirements

For all code changes:
1. **Unit Tests:** Test individual functions/methods
2. **Integration Tests:** Test component interactions
3. **Edge Cases:** Test boundary conditions and error cases
4. **Regression Tests:** Ensure old bugs don't resurface

---

## Testing Strategy

### Test Organization

**To be defined based on testing framework:**

```
tests/
├── unit/           # Unit tests
├── integration/    # Integration tests
├── e2e/           # End-to-end tests
└── fixtures/      # Test data and mocks
```

### Running Tests

**To be defined:**
```bash
# Run all tests
# npm test
# pytest

# Run specific test suite
# npm test -- unit
# pytest tests/unit

# Run with coverage
# npm test -- --coverage
# pytest --cov
```

### Writing Tests

**Guidelines:**
1. **Test file naming:** Match source file with `.test.` or `_test` suffix
2. **Test naming:** Describe what is being tested and expected behavior
3. **AAA Pattern:** Arrange, Act, Assert
4. **Isolation:** Tests should be independent
5. **Coverage:** Aim for >80% code coverage

**Example structure:**
```javascript
describe('ComponentName', () => {
  describe('methodName', () => {
    it('should do something when condition is met', () => {
      // Arrange
      const input = setupTestData();

      // Act
      const result = methodName(input);

      // Assert
      expect(result).toBe(expectedValue);
    });
  });
});
```

---

## Git Workflow

### Branch Naming

- **Feature branches:** `claude/<feature-name>-<session-id>`
- **Bug fixes:** `claude/fix-<bug-description>-<session-id>`
- **Hotfixes:** `hotfix/<issue-description>`

**Important:** All Claude-assisted branches MUST:
- Start with `claude/`
- End with the matching session ID
- Failure to follow this will result in push failures (403 errors)

### Commit Messages

Follow conventional commits format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `style:` Code style changes (formatting, etc.)
- `refactor:` Code refactoring
- `test:` Adding or updating tests
- `chore:` Maintenance tasks

**Examples:**
```
feat(auth): add OAuth2 authentication

Implement OAuth2 authentication flow using Google provider.
Includes login, callback handling, and token refresh.

Closes #123
```

```
fix(api): prevent race condition in data sync

Add mutex lock to prevent concurrent updates to shared state.
```

### Push and Pull Requests

**Pushing changes:**
```bash
# Always use -u flag for first push
git push -u origin claude/<branch-name>

# For network failures, retry with exponential backoff:
# Wait 2s, 4s, 8s, 16s between retries (up to 4 retries)
```

**Creating Pull Requests:**
1. Push your branch to origin
2. Create PR with descriptive title and body
3. Include:
   - Summary of changes
   - Testing performed
   - Related issues/tickets
   - Breaking changes (if any)

**Network Error Handling:**
- Retry up to 4 times with exponential backoff
- Wait times: 2s, 4s, 8s, 16s
- Applies to: git push, git fetch, git pull

---

## Common Tasks

### Adding a New Feature

1. Create feature branch
2. Implement feature with tests
3. Update documentation
4. Commit and push
5. Create pull request

### Fixing a Bug

1. Reproduce the bug
2. Write a failing test
3. Fix the bug
4. Verify test passes
5. Commit and push

### Updating Dependencies

**To be defined based on package manager:**
```bash
# Check for updates
# npm outdated
# pip list --outdated

# Update dependencies
# npm update
# pip install --upgrade -r requirements.txt

# Test after updates
# npm test
# pytest
```

### Running Code Quality Tools

**To be defined:**
```bash
# Linting
# npm run lint
# pylint src/

# Formatting
# npm run format
# black src/

# Type checking
# npm run type-check
# mypy src/
```

---

## Troubleshooting

### Common Issues

**Git Push Failures (403 Error):**
- **Cause:** Branch name doesn't follow required format
- **Solution:** Ensure branch starts with `claude/` and ends with session ID
- **Example:** `claude/add-feature-IbjcY` (not `feature/add-feature`)

**Network Errors During Git Operations:**
- **Cause:** Temporary network issues
- **Solution:** Retry with exponential backoff (2s, 4s, 8s, 16s)
- **Max retries:** 4 attempts

**Build Failures:**
- Check dependency versions
- Clear cache/node_modules
- Verify environment variables
- Check for conflicting dependencies

**Test Failures:**
- Run tests in isolation
- Check for stale test data
- Verify test environment setup
- Look for race conditions

### Getting Help

**Resources:**
- Project documentation in `/docs`
- Code comments and inline documentation
- Git history and commit messages
- Issue tracker and discussions

**When stuck:**
1. Read existing code for patterns
2. Check git history for similar changes
3. Review test files for usage examples
4. Search for error messages in issues

---

## Maintenance

### Updating This Document

This document should be updated when:
- Project structure changes significantly
- New conventions are adopted
- Workflows are modified
- Common issues are identified

**Update guidelines:**
- Keep information current and accurate
- Remove obsolete information
- Add examples for new patterns
- Update the "Last Updated" date at the top

### Regular Reviews

Review this document:
- When onboarding new contributors
- After major architectural changes
- Quarterly as part of documentation maintenance
- When AI assistants encounter recurring issues

---

## Notes for Future Development

This section should be updated as the project evolves:

- [ ] Define the primary tech stack
- [ ] Add specific installation instructions
- [ ] Document environment setup
- [ ] Add code style configuration files
- [ ] Set up testing framework
- [ ] Configure CI/CD pipeline
- [ ] Add deployment procedures
- [ ] Document database schemas (if applicable)
- [ ] Add API documentation (if applicable)
- [ ] Set up monitoring and logging
- [ ] Define security policies
- [ ] Add contribution guidelines

---

**Remember:** This is a living document. Keep it updated as the project grows and evolves. The more accurate and comprehensive this guide, the more effective AI assistants can be in helping with development tasks.
