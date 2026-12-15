# Contributing to TroubleDB

Thank you for your interest in contributing to **TroubleDB**! This guide covers our branching workflow, commit conventions, local verification steps, and review expectations.

## Table of Contents

- [Before You Start](#before-you-start)
- [Reporting Bugs & Requesting Features](#reporting-bugs--requesting-features)
- [Git Flow & Branching Model](#git-flow--branching-model)
- [Commit Message Convention](#commit-message-convention)
- [Local Development & Checks](#local-development--checks)
- [Pull Request & Review Guidelines](#pull-request--review-guidelines)
- [AI & Coding Agents Policy](#ai--coding-agents-policy)
- [License](#license)

---

## Before You Start

- **Small fixes** (minor bug fixes, targeted tests) can go straight to a Pull Request against `dev`.
- **Documentation is discouraged**: Do not add documentation files, unsolicited doc edits, or verbose comments unless explicitly requested by maintainers. Prefer clear, self-documenting code and tests.
- **Large features, public API changes, storage format changes, or architectural shifts** must be discussed **before** writing code:
  1. Search existing Issues to avoid duplicate efforts.
  2. Open an Issue describing the problem, motivation, proposed design, trade-offs, and alternatives considered.
  3. Wait for alignment with maintainers before investing significant implementation effort.

---

## Reporting Bugs & Requesting Features

### Bug Reports

When opening a bug report, please include:

- **Summary**: A clear, concise description of the unexpected behavior.
- **Environment**: OS, architecture, Rust toolchain version (`rustc --version`), and TroubleDB version or commit hash.
- **Steps to Reproduce**: Minimal, deterministic steps or a small reproducer snippet/test case.
- **Expected vs. Actual Behavior**: What should happen versus what actually happened (include logs, stack traces, or panics).

### Feature Requests

When proposing a new feature or design change, please include:

- **Problem Statement**: What problem or use case are you trying to solve?
- **Proposed Solution**: High-level design and expected behavior or API shape.
- **Alternatives & Trade-offs**: Other approaches considered and why the proposed direction fits TroubleDB best.
- **Scope / Non-Goals**: What is intentionally left out of the proposal.

---

## Git Flow & Branching Model

TroubleDB follows the **classic Git Flow** model. All day-to-day development is integrated into `dev`; `main` always reflects release-ready code.

### Branches

| Branch | Created from | Merged into | Merge Strategy | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `main` | — | — | Protected | Production-ready releases, tagged `vX.Y.Z` |
| `dev` | `main` | `main` (releases) | Protected | Primary integration branch for upcoming releases |
| `feature/<name>` | `dev` | `dev` | **Squash & Merge** | New features and enhancements |
| `bugfix/<name>` | `dev` | `dev` | **Squash & Merge** | Non-urgent bug fixes for the next release |
| `hotfix/<name>` | `main` | `main` & `dev` | Merge commit | Urgent fixes for an already-released version on `main` |

> **Branch naming**: Use lowercase kebab-case with a short, descriptive name (e.g., `feature/wal-checksums`, `bugfix/fix-compaction-race`, `hotfix/0.1.1-crash-on-empty-page`).

### Contributor Workflow

1. Fork the repository (for external contributors) and sync with the latest `dev`:
   ```bash
   git fetch origin
   git checkout dev
   git pull origin dev
   ```
2. Create a branch from `dev`:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. Implement your changes along with tests.
4. Keep your branch up to date with `dev` by rebasing before opening or finalizing a PR:
   ```bash
   git fetch origin
   git rebase origin/dev
   ```
5. Push your branch and open a Pull Request targeting **`dev`** (never directly to `main`, unless submitting an approved `hotfix/*`).
6. Once approved and CI passes, maintainers will integrate `feature/*` and `bugfix/*` branches into `dev` via **Squash & Merge**.

---

## Commit Message Convention

We follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/):

```text
<type>(<optional scope>): <short imperative description>

[optional body]
```

### Allowed Types

- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation changes only
- `refactor`: Code restructuring without changing behavior
- `perf`: Performance improvement
- `test`: Adding or updating tests
- `chore`: Maintenance, dependency updates, tooling
- `ci`: CI/CD configuration changes
- `build`: Build system or Cargo workspace configuration changes

### Notes

- Use the imperative mood in the subject line (e.g., `feat(storage): add CRC32 verification for WAL frames`, not `added CRC32`).
- Mark breaking changes with `!` after the type/scope (e.g., `feat(api)!: change transaction commit signature`) and explain the migration path in the body/footer.
- Because `feature/*` and `bugfix/*` PRs are merged into `dev` via **Squash & Merge**, **your PR title must also follow Conventional Commits** — it becomes the final commit message on `dev`.

---

## Local Development & Checks

Before opening or updating a Pull Request, run the full Rust check suite locally and ensure everything passes cleanly:

```bash
# 1. Check formatting
cargo fmt --all -- --check

# 2. Run Clippy lints (warnings are treated as errors)
cargo clippy --all-targets --all-features -- -D warnings

# 3. Run the test suite
cargo test --all-targets --all-features
```

Additional expectations:

- Follow all rules in [CODING_STANDARDS.md](./CODING_STANDARDS.md).
- Add unit and/or integration tests covering new behavior and edge cases.
- For bug fixes, include a regression test that fails without your fix and passes with it.
- Keep `unsafe` code strictly justified with a `// SAFETY: ...` comment explaining the invariants upheld.

---

## Pull Request & Review Guidelines

To help reviewers give fast, thorough feedback:

- **Keep PRs focused and small**: One logical change per PR. Avoid mixing unrelated refactors, formatting changes, or feature work.
- **Explain *why*, not just *what***: In the PR description, outline the motivation, key design decisions, trade-offs, and how you tested the change.
- **Link related issues**: Reference the relevant Issue or RFC (e.g., `Closes #42`, `Refs #17`).
- **Green CI required**: All automated checks (formatting, linting, tests, builds) must pass before review completion and merge.
- **Respond constructively**: Address all review comments, explain reasoning when you disagree, and re-request review once updates are pushed.
- **No unnecessary documentation**: Avoid adding documentation files or obvious comments; keep code self-documenting and only add comments for non-obvious invariants or `// SAFETY:` justifications.

---

## AI & Coding Agents Policy

You are welcome to use AI assistants and coding agents when contributing to TroubleDB. Explicit disclosure of AI usage is **not** required, **provided** you strictly uphold the following standards:

1. **Full Human Ownership**: You are personally responsible for every line of code, comment, and test in your Pull Request. You must thoroughly understand the implementation and be able to explain and defend all design choices during code review.
2. **Real Verification**: Every change must be compiled, tested, and verified locally. Do not submit unverified generated code, fabricated benchmarks, or shallow tests that merely mirror implementation details instead of validating real behavior and edge cases.
3. **No Low-Effort ("Slop") PRs**: Large, unfocused, or mechanically generated PRs that shift the review burden onto maintainers will be closed without review.
4. **Respect Repository Rules & Licensing**: Ensure any agent you use follows the repository's conventions (including `AGENTS.md` when present) and never introduces code copied from license-incompatible sources.

For full details and guidelines, see [.github/AI_POLICY.md](./.github/AI_POLICY.md).

---

## License

By contributing to TroubleDB, you agree that your contributions will be licensed under the [Apache License, Version 2.0](./LICENSE).
