<!-- For PRs targeting dev, use a Conventional Commits title, e.g. "fix(wal): reject truncated frames". -->

## Summary and motivation

<!-- Explain what changed and why in your own words. Link the related issue or RFC if applicable.
If you use AI to translate your description, write in your native language first.
Check that the English translation preserves your meaning, then quote it below the original using >. -->

## Design and compatibility

<!-- Explain the design decisions and trade-offs that matter for review. Link any prior design discussion.
If this is a breaking change, mark the title with ! and describe how users can migrate. -->

## Tests and measurements

<!-- Describe the behavior and edge cases you verified.
For a bug fix, name the regression test that fails before the fix and passes after it.
For a non-trivial optimization, include before-and-after measurements and how to reproduce them. -->

## Local verification

<!-- Check each command after it passes locally. If you could not run a check, explain why. -->

- [ ] `cargo fmt --all -- --check`
- [ ] `cargo clippy --all-targets --all-features -- -D warnings`
- [ ] `cargo test --all-targets --all-features`
