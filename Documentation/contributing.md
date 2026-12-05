# Contributing to ZEEV

Thank you for your interest in contributing to ZEEV! This guide will help you get started with the contribution process.

## Ways to Contribute

- **Code** — Fix bugs, add features, improve performance
- **Testing** — Write tests, find bugs, verify fixes
- **Documentation** — Improve docs, fix typos, add examples
- **Review** — Review pull requests, provide feedback
- **Community** — Help others, answer questions, spread the word

## Getting Started

### 1. Fork the Repository

Fork the ZEEV repository on GitHub and clone your fork:

```bash
git clone https://github.com/YOUR_USERNAME/blockcorezeevsecurity.git
cd blockcorezeevsecurity
git remote add upstream https://github.com/blockcorezeevsecurity/blockcorezeevsecurity.git
```

### 2. Create a Branch

Create a feature branch for your changes:

```bash
git checkout -b feature/your-feature-name
```

### 3. Make Changes

Follow our [Coding Style](./coding-style.md) guidelines when writing code.

### 4. Write Tests

All new code should include tests. See [Testing Guidelines](./testing-guidelines.md).

### 5. Run Tests

Make sure all tests pass:

```bash
cd src
dotnet test
```

### 6. Commit Changes

Write clear, descriptive commit messages:

```
Summarize change in 50 characters or less

Provide more detail after the first line. Leave one blank line below
the summary and wrap all lines at 72 characters or less.

If the change fixes an issue, indicate which issue:

Fix #42
```

### 7. Push and Create PR

```bash
git push origin feature/your-feature-name
```

Then create a Pull Request on GitHub.

## Contribution Guidelines

### Before You Start

- **Check existing issues** — Someone may already be working on it
- **Discuss big changes** — Open an issue first for significant changes
- **Start small** — Begin with small, focused contributions

### Code Quality

- **Follow coding style** — See [Coding Style](./coding-style.md)
- **Write tests** — All new code should have tests
- **Document public API** — Use XML comments for public methods
- **Keep it simple** — Prefer clear, straightforward solutions

### Pull Request Process

1. **One PR per feature** — Don't mix unrelated changes
2. **Keep it focused** — Each PR should address one issue or feature
3. **Update documentation** — If you change behavior, update docs
4. **Be responsive** — Address review feedback promptly

### What We Look For

- ✅ Clean, readable code
- ✅ Comprehensive tests
- ✅ Clear commit messages
- ✅ Updated documentation
- ✅ No breaking changes (unless discussed)
- ✅ Follows existing patterns

### What to Avoid

- ❌ Large, unfocused PRs
- ❌ Code without tests
- ❌ Style-only changes (unless fixing linting)
- ❌ Changes to licensing headers
- ❌ Committing secrets or credentials

## Reporting Issues

### Bug Reports

When reporting bugs, include:

- **Description** — What happened vs. what you expected
- **Steps to reproduce** — How to trigger the bug
- **Environment** — OS, .NET version, ZEEV version
- **Logs** — Relevant log output
- **Screenshots** — If applicable

### Feature Requests

When requesting features:

- **Describe the problem** — What problem does this solve?
- **Proposed solution** — How do you envision it working?
- **Alternatives** — Other approaches you considered
- **Context** — Why is this important?

## Code Review

### For Authors

- **Self-review first** — Review your own changes before requesting review
- **Respond to feedback** — Address all review comments
- **Be open to suggestions** — Reviewers may have different perspectives

### For Reviewers

- **Be constructive** — Focus on the code, not the person
- **Explain your reasoning** — Help authors understand your feedback
- **Acknowledge good work** — Positive feedback matters too

## Development Setup

### Prerequisites

- .NET 11.0 SDK
- Git
- Visual Studio 2022 or compatible IDE

### Building

```bash
cd src
dotnet restore Blockcore.sln
dotnet build Blockcore.sln
```

### Running Tests

```bash
# All tests
dotnet test

# Unit tests only
dotnet test --filter "FullyQualifiedName!~IntegrationTests"

# Integration tests only
dotnet test --filter "FullyQualifiedName~IntegrationTests"
```

## Community

### Communication

- **GitHub Issues** — Bug reports and feature requests
- **GitHub Discussions** — General questions and ideas
- **Pull Requests** — Code review and discussion

### Code of Conduct

- Be respectful and inclusive
- Focus on what's best for the community
- Accept constructive criticism gracefully
- Show empathy towards others

## License

By contributing to ZEEV, you agree that your contributions will be licensed under the [MIT License](../LICENSE).

## Questions?

If you have questions about contributing:

1. Check existing documentation
2. Search existing issues and discussions
3. Open a new issue with your question

## Thank You!

Every contribution matters. Whether it's a typo fix or a major feature, your help makes ZEEV better for everyone.

## Related Documentation

- [Coding Style](./coding-style.md) — Code formatting and conventions
- [Testing Guidelines](./testing-guidelines.md) — How to write tests
- [Getting Started](./getting-started.md) — Build and run instructions
