# Contributing to NexusAgent Rules

Thank you for your interest in contributing! 🎉

## How to Contribute

### Reporting Issues

1. Check if the issue already exists
2. Use the issue template
3. Provide clear reproduction steps

### Adding New Rules

1. **Fork** the repository
2. **Create** a new branch: `git checkout -b feature/rule-name`
3. **Add** your rule file in the appropriate directory:
   - `rules/core/` - Core rules (always active)
   - `rules/languages/` - Language-specific rules
   - `rules/platforms/` - Platform-specific rules
   - `rules/devops/` - DevOps/infrastructure rules
4. **Follow** the rule file format (see below)
5. **Test** your rule with a real project
6. **Submit** a Pull Request

### Rule File Format

```markdown
---
description: Brief description of what this rule does
globs: ["*.ext", "pattern/*"]  # Files that trigger this rule
alwaysApply: false             # Set true for core rules
---

# Rule Name

## Purpose
What problem does this rule solve?

## Guidelines
1. Guideline one
2. Guideline two

## Common Mistakes
- ❌ Bad practice
- ✅ Good practice

## Verification Commands
```bash
command-to-verify
```
```

### Commit Convention

Use [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation
- `refactor:` Code refactoring
- `test:` Adding tests

Example: `feat: add kotlin language rules`

## Code of Conduct

Be respectful, inclusive, and constructive. We're all here to learn and improve.

## Questions?

Open an issue with the `question` label.
