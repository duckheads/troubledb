# Coding Standards

These standards apply to all code in **TroubleDB** (both human-written and AI-assisted).

---

## Memory & Allocations

- **Dynamic (heap) allocation is discouraged**: avoid dynamic allocations wherever possible, especially on hot paths (reads, writes, encoding/decoding, query execution).
- **Prefer stack and inline storage**: use fixed-size arrays or stack values for small, bounded data.
- **Prefer borrowing over owning**: accept slices (`&[u8]`, `&str`) and references rather than `Vec`, `String`, or `.clone()`.
- **Reuse buffers**: prefer passing mutable scratch buffers (`&mut Vec<u8>`) and calling `.clear()` across iterations instead of allocating per operation.
- **Pre-allocate when size is known**: use `Vec::with_capacity`, `String::with_capacity`, or `HashMap::with_capacity` when upper bounds or exact sizes are known.
- **Avoid unnecessary heap indirection**: avoid `Box`, `Arc`, and heap-allocated trait objects (`Box<dyn Trait>`, `Arc<dyn Trait>`).

---

## Traits & Dynamic Dispatch

- **Prefer concrete types**: use concrete structs, enums, and direct functions/methods by default.
- **Use traits only for runtime substitution**: introduce custom traits only when implementations genuinely need to be swapped at runtime; avoid single-implementation traits and speculative abstractions.
- **Limit dynamism to function/method calls**: strive to keep dynamic dispatch limited to calling functions/methods (e.g., `&dyn Trait` or function pointers) rather than dynamically allocating polymorphic objects on the heap.

---

## Performance & Concurrency

- **Keep lock scopes minimal**: never hold a `Mutex` or `RwLock` across I/O, syscalls, blocking operations, or expensive computation.
- **Prefer cache-friendly layouts**: favor contiguous structures (`Vec`, flat byte buffers) over pointer-heavy structures (`LinkedList`, nested `Box` trees).
- **Eliminate redundant copies**: use zero-copy parsing and slicing wherever possible.
- **Measure performance changes**: back non-trivial performance optimizations with benchmarks or profiling data, not guesses.

---

## Error Handling

- **Fail fast on required environment**: always use `.expect("...")` with a clear message for required environment variables and mandatory configuration. Do **not** silently fall back, substitute defaults, or try to recover missing/invalid required values in code.
- **Avoid `.unwrap()` in production code**: do not use `.unwrap()` outside of tests; return structured `Result` errors and propagate recoverable runtime errors with `?`, preserving enough context to diagnose failures.
- **Allowed explicit macros**: `todo!()`, `unimplemented!()`, and `unreachable!()` are allowed where appropriate.

---

## Safety & `unsafe`

- **Avoid `unsafe` by default**: prefer safe Rust unless `unsafe` is strictly required for a low-level primitive or proven performance bottleneck.
- **Minimize and justify every block**: keep each `unsafe` block as small as possible and document the upheld invariants immediately above it with a `// SAFETY: ...` comment.

---

## Code Style, Structure & Comments

- **Keep files up to 200 lines**: keep each source file at or under 200 lines of code; split larger files into smaller, focused submodules.
- **`mod.rs` is imports and module wiring only**: `mod.rs` files must contain only module declarations (`mod` / `pub mod`) and imports/re-exports (`use` / `pub use`) — no implementation logic, types, or functions.
- **Write self-documenting code**: prefer clear naming, small cohesive functions, and explicit types over explanatory prose.
- **No unnecessary documentation or comments**:
  - Do not create standalone documentation files unless explicitly requested.
  - Do not write comments that restate what the code already says.
  - Add comments only for non-obvious invariants, tricky edge cases, algorithmic trade-offs, or `// SAFETY:` proofs.
- **Keep diffs minimal**: do not reformat, rename, or refactor unrelated code in the same change.
- **Keep dependencies lean**: do not add new crates to `Cargo.toml` without a clear justification and maintainer approval.

---

## Testing

- **Colocate unit tests**: write unit tests (`#[cfg(test)] mod tests`) directly inside the same file where the tested function or method is defined.
- **Deterministic tests only**: avoid flaky timing assumptions, arbitrary sleeps, or unseeded randomness.
- **Test real behavior**: cover boundary conditions, corrupted/invalid inputs, error paths, and concurrency edge cases rather than mirroring implementation details.
- **Regression tests**: every bug fix must include a test that fails before the fix and passes after it.

---

## Automated Checks

All code must pass without warnings:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-targets --all-features
```
