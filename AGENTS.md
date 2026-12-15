# AGENTS.md

Self-contained instructions for AI coding agents working in the **TroubleDB** repository.

## Project Context

- **Project**: TroubleDB — a database engine written in **Rust**.
- **License**: [Apache-2.0](./LICENSE) (never introduce code from license-incompatible sources).
- **Companion references**:
  - [CODING_STANDARDS.md](./CODING_STANDARDS.md) — Rust, allocation, dispatch, safety, and testing standards.
  - [CONTRIBUTING.md](./CONTRIBUTING.md) — Git Flow, commit conventions, and PR rules.
  - `.github/AI_POLICY.md` (when present) — AI contribution policy.

---

## Working Protocol

- **Read before editing**: inspect existing modules, types, tests, and invariants around the target area before making changes.
- **Clarify ambiguities**: when requirements, public APIs, storage formats, or architectural trade-offs are unclear, ask instead of guessing.
- **Minimal, focused diffs**: change only what is directly required for the task. Do not refactor, rename, or reformat unrelated code.
- **Report rule violations**: if you encounter existing code that violates any principle in this file or [CODING_STANDARDS.md](./CODING_STANDARDS.md), explicitly notify the operator (user) with the file, location, and violated principle instead of ignoring it or silently refactoring unrelated code.
- **No fabricated results**: never invent benchmarks, measurements, or claim checks/tests passed without actually running them.
- **No unapproved dependencies**: do not add, remove, or upgrade crates in `Cargo.toml` without explicit user approval.

---

## Hard Engineering Rules

### 1. Memory, Allocations & Data Layout
- **Dynamic (heap) allocation is discouraged**: avoid heap allocations wherever possible, especially on hot paths (reads, writes, encoding/decoding, query execution).
- **Prefer stack and inline storage**: use fixed-size arrays and stack values for small, bounded data.
- **Prefer borrowing and zero-copy**: accept `&[u8]`, `&str`, and references instead of `Vec`, `String`, or `.clone()`.
- **Reuse buffers & pre-allocate**: pass reusable scratch buffers (`&mut Vec<u8>` + `.clear()`) across operations; use `with_capacity` when sizes or upper bounds are known.
- **Cache-friendly layouts**: prefer contiguous storage (`Vec`, flat byte buffers) over pointer-chasing structures (`LinkedList`, deeply nested `Box` trees).
- **Avoid heap indirection**: avoid `Box`, `Arc`, `Box<dyn Trait>`, and `Arc<dyn Trait>`.

### 2. Traits & Dynamic Dispatch
- **Concrete types by default**: use concrete structs, enums, and direct functions/methods.
- **Traits only for runtime substitution**: introduce custom traits only when implementations genuinely need to be swapped at runtime. Do not create single-implementation traits or speculative abstractions; use `enum` for closed sets of variants.
- **Limit dynamism to function/method calls**: when dynamic dispatch is needed, strive to dispatch only functions/methods (`&dyn Trait` or `fn(...)` pointers) without heap-allocating polymorphic objects.

### 3. Error Handling & Fail-Fast Environment
- **Required environment / configuration**: always use `.expect("...")` with a clear message for mandatory environment variables or required configuration. Do **not** add hidden fallback defaults or try to recover missing/invalid required values in code.
- **No `.unwrap()` in production code**: do not use `.unwrap()` outside of tests. Return structured `Result` errors and propagate recoverable runtime errors with `?`, preserving diagnostic context.
- **Allowed explicit macros**: `todo!()`, `unimplemented!()`, and `unreachable!()` are allowed where appropriate.
- **Invariants vs. external input**: use `debug_assert!` for internal invariants guaranteed by construction, and explicit `Result` errors for untrusted/external inputs.

### 4. Database Engine & Reliability Invariants
- **Treat external bytes as untrusted**: validate lengths, offsets, magic bytes, and checksums on all data read from disk or network before indexing, slicing, or decoding.
- **Explicit binary encoding & arithmetic**: use explicit endianness (`to_le_bytes`/`from_le_bytes` or `to_be_bytes`/`from_be_bytes`) and checked arithmetic (`checked_add`, `checked_sub`, `try_from`) instead of silent overflows or truncating `as` casts.
- **Protect durability & atomicity**: preserve crash-safety invariants and flush/sync ordering; never silently swallow I/O errors or leave partially written state unmarked on error paths.
- **Protect formats & public APIs**: do not alter on-disk formats, wire protocols, or public APIs unless explicitly requested.

### 5. Concurrency & Locking
- **Minimal critical sections**: never hold a `Mutex` or `RwLock` across I/O, syscalls, blocking operations, or expensive computation.
- **Prevent deadlocks & races**: keep lock acquisition order consistent and ensure error paths leave shared state consistent.

### 6. `unsafe` Rust Discipline
- Avoid `unsafe` unless explicitly requested or strictly necessary for a low-level primitive or proven performance bottleneck.
- Every `unsafe` block must be as small as possible and immediately preceded by a `// SAFETY: ...` comment proving all upheld invariants (bounds, alignment, validity, aliasing, lifetimes).

### 7. Module & File Structure
- **File size limit (<= 200 lines)**: keep every source file at or under 200 lines of code; split larger files into smaller, focused submodules.
- **`mod.rs` imports and wiring only**: `mod.rs` files must contain only module declarations (`mod` / `pub mod`) and imports/re-exports (`use` / `pub use`) — no implementation logic, types, or functions.

### 8. Documentation & Comments
- **No unsolicited documentation**: do **not** create `.md` files, architecture write-ups, changelogs, summaries, or verbose doc-comments unless explicitly requested.
- **No obvious comments**: write clear, self-documenting code. Comment only non-obvious invariants, subtle trade-offs, edge cases, or `// SAFETY:` proofs.

---

## Testing Standards

- **Colocate unit tests**: write unit tests (`#[cfg(test)] mod tests`) directly inside the same file where the tested function or method is defined.
- **Deterministic tests only**: no arbitrary `sleep`, flaky timing assumptions, or unseeded randomness.
- **Validate real behavior**: cover boundary conditions, empty/max inputs, corrupted/malformed inputs, error paths, and concurrency edge cases rather than mirroring implementation details.
- **Regression tests**: every bug fix must include a test that fails before the fix and passes after it.
- **Benchmarks for optimizations**: back non-trivial performance changes with measurements, not guesses.

---

## Git & Workflow Rules

- **Branching (Git Flow)**:
  - `main` — protected, production-ready releases tagged `vX.Y.Z`.
  - `dev` — protected, primary integration branch (merged into `main` for releases).
  - `feature/<name>` and `bugfix/<name>` — branch from `dev`, merge into `dev` via **Squash & Merge**.
  - `hotfix/<name>` — branch from `main`, merge into `main` and `dev` via merge commit.
  - Use lowercase kebab-case for branch names (e.g., `feature/wal-checksums`).
  - Never commit or push directly to `main` or `dev`.
- **Commit messages (Conventional Commits 1.0.0)**:
  - Format: `<type>(<optional scope>): <short imperative description>`
  - Types: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `chore`, `ci`, `build` (add `!` for breaking changes).
  - PR titles targeting `dev` must also follow Conventional Commits (they become the squashed commit message).
- **Git safety**: never run destructive git operations (`reset --hard`, force-push, history rewrites) unless explicitly instructed.

---

## Required Verification

After any Rust code change, run the full check suite and fix all errors/warnings before finishing:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-targets --all-features
```

If any check cannot be run (for example, before a Cargo workspace exists), explicitly report what was and was not verified.

---

## Definition of Done

Before reporting completion, verify that:

- [ ] Changes follow all memory, allocation, trait/dispatch, error-handling, file structure (`<= 200` lines, `mod.rs` imports only), and safety rules above.
- [ ] On-disk formats, wire protocols, and public APIs were not changed without explicit approval.
- [ ] No unapproved crates were added and diffs contain no unrelated refactors or reformatting.
- [ ] No unsolicited documentation files or redundant comments were created.
- [ ] Deterministic unit/integration tests (and regression tests for fixes) were added and pass.
- [ ] `cargo fmt`, `cargo clippy`, and `cargo test` pass with zero warnings (when a Cargo workspace exists).
