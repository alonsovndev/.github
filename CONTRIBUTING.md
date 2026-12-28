# Contributing

Thanks for contributing to projects in `alonsovndev`.

The goal of this organization is to publish useful, well-engineered open-source
software. Contributions are welcome, but they need to be clear, scoped, and
maintainable.

## Before you start

1. Read the repository README and any setup instructions.
2. Check for an existing issue or discussion before opening a new one.
3. For larger changes, open an issue first so the direction can be discussed.

## What makes a strong contribution

- The problem is clearly described.
- The change is focused and does not mix unrelated work.
- Documentation and tests are updated when needed.
- The pull request explains the reasoning, not just the code diff.

## Pull request guidelines

1. Keep pull requests small enough to review quickly.
2. Link the relevant issue when one exists.
3. Describe user-visible behavior changes.
4. Add or update tests when the repository has a test suite.
5. Update docs when setup, behavior, or public APIs change.

## Git workflow

Use `main` as the normal integration branch and create short-lived working branches from its current revision. Use a fork for external contributions or a named branch directly when you have write access. Keep each PR focused on one logical change, use a Conventional Commit title, and require passing checks and the repository's review requirements before squash merging. Start new work from fresh `main` after merge; repository-configured automatic head-branch cleanup is allowed, but do not delete branches that contain additional work. Do not push directly to `main` or bypass protections. Release and hotfix procedures remain repository-specific.

For repositories with an established different branching or release model, follow their documented policy until the migration is reviewed. See the [engineering handbook Git standard](https://github.com/alonsovndev/engineering-handbook/blob/main/docs/git/README.md).

## Reporting bugs

When reporting a bug, include:

- what you expected to happen
- what actually happened
- steps to reproduce the issue
- operating system, runtime, and version details when relevant
- logs, screenshots, or a minimal reproduction if available

## Proposing features

Feature requests should explain the problem first. A good request answers:

- who the change helps
- what limitation exists today
- why the change belongs in the repository
- whether a smaller alternative would solve the same problem

## Good first contributions

The easiest high-value contributions are usually:

- fixing unclear documentation
- improving examples
- adding missing validation or tests
- cleaning up developer experience issues

## License for contributions

Unless stated otherwise, contributions are made under the MIT License
used by the repository.
