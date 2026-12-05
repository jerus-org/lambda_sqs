# CLAUDE.md

Rules for Claude Code working in this repository. They supplement the
organisation's shared agent rules, which the session's environment attaches as
a private repository. If that repository is not attached, say so before the
first commit and stop until the user confirms.

## Non-negotiable rules

These hold whether or not the shared rules are loaded.

- Never commit to `main`. Branch from a freshly fetched `origin/main`.
- Never merge, approve or close a pull request: open it, return the URL, and
  recommend closure.
- Stop and report before any commit, amend or push, and wait for "go",
  "commit and push" or "commit and pr".
- Commits are signed as the agent's GitHub account, never as
  `noreply@anthropic.com`. Check `git var GIT_AUTHOR_IDENT` before the first
  commit.
- Report a security finding privately, never in a public issue, PR, comment, doc
  or commit message. Say nothing public about it, not even that one exists.
- Never print a token or key.

## Overview

**lambda_sqs** is a small Rust library for AWS Lambda functions that handle SQS
events. SQS delivers messages in batches; the crate wraps `lambda_runtime` to
accept a batch and turn it into a `Vec` of the caller's own type. It ships one
crate, `lambda_sqs`, to crates.io.

## Architecture

```
crates/lambda_sqs/
├── src/
│   ├── lib.rs        # public interface and the doc examples
│   └── domain.rs     # the SQS event types
└── release.toml, release-hook.sh
```

- There is no `tests/` directory and no `#[cfg(test)]` module: the tests are the
  doc examples. Add a doc example or a `#[cfg(test)]` module at the end of the
  file when behaviour changes.
- There is no `deny.toml`, `rustfmt.toml` or `.cargo/audit.toml`: formatting is
  the default and `cargo audit` runs with no ignores.
- `pcu.toml` holds the `verify-signatures` policy. It is read from `main`, never
  from the branch under review. Only GitHub App bot addresses go in its allow
  list; people are trusted by being collaborators with write access.
- `PRLOG.md` and `crates/lambda_sqs/CHANGELOG.md` are generated from the
  Conventional Commit titles: do not edit them.

## Development commands

```bash
cargo fmt --all -- --check
cargo clippy --all --tests --all-features -- -D warnings
cargo nextest run --workspace --all-features            # `cargo test` runs the same tests
cargo test --doc
cargo audit -D warnings
cargo msrv verify                                       # workstation tool
```

## Repository-specific rules

- Edition 2021. `rust-version` is 1.82, set once in the workspace `Cargo.toml`:
  keep it in step with the `min_rust_version` pipeline parameter in
  `.circleci/config.yml` and the Rust version badge in both READMEs.
- Tag prefix: crate `lambda_sqs-v<VERSION>`. `release.toml` consolidates the
  release commits and signs the commit and tag.
- A release rewrites the `lambda_sqs = "x.y.z"` version text in
  `crates/lambda_sqs/README.md`: do not edit that version string by hand.

## CI/CD

CircleCI, 3-file model (`.circleci/{config.yml,release.yml,update_prlog.yml}`)
on `jerus-org/circleci-toolkit` (version pinned in those files, bumped by
Renovate). Release calculates versions before an approval gate, then
`toolkit/release_crate` and `toolkit/release_prlog`. A pull request runs
`verify_commit_signatures`, which reads `pcu.toml` from `main`, the required and
optional builds, the common tests, the doc build, idiomatic Rust (fmt and
clippy) and the security audit. Two
GitHub Actions workflows also run: a security audit when a `Cargo.toml` or
`Cargo.lock` changes, and FOSSA licence scanning.
