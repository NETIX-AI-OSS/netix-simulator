# AGENTS.md

Guidance for coding agents and people working in this repository.

## What this is
A thin binary crate. `src/main.rs` registers the BACnet, Modbus and OPC UA simulator adapters and
hands control to `sim_core::run`; everything else lives in netix-protocol-core, pinned by git tag.
People use it to test clients and gateways without hardware. The worst failures are a pin that
drifts and a broken `--emit-republisher-config` output that the republisher then loads.

## Before you change anything
Read `REVIEWER.md`: it holds the rules a reviewer applies here. Treat every `INV-n` as a
constraint.

## Commands
- `cargo fmt --all -- --check`: formatting, as CI runs it.
- `cargo clippy --locked --all-targets -- -D warnings`: lint.
- `cargo build --locked` and `cargo test --locked`: this crate has no tests of its own; the gate
  is that it builds against the pinned core.
- `cargo tree --locked -e normal | grep -w iced`: must print nothing; no GUI code in the binary.
- `cargo run --locked -- --no-tui`: serves the sample config headless.

## Delivery workflow

- Read `REVIEWER.md` before changing anything: it holds the rules a reviewer applies here.
- Every pull request body has three sections: Summary (what changed and why), Evidence (output
  from running something, not reasoning) and Merge danger (can it be undone by reverting, and
  who is affected if it is wrong).
- This repository is public. Put no customer name, host name, internal repository name or
  internal reasoning in code, commits, issues or pull requests.
- Automated agents never merge, enable auto-merge, push to the default branch or create
  release tags.

## Traps
- Protocol logic does not belong here. Adding a protocol is one `register_sim` call in
  `src/main.rs` plus a dependency line, after the adapter is tagged in netix-protocol-core.
- All four core crates in `Cargo.toml` share one `tag = "vX.Y.Z-core"`, and `Cargo.lock` moves to
  that tag in the same change. Never pin a branch or a path.
- The first build fetches the core crates over git. `.cargo/config.toml` keeps
  `git-fetch-with-cli = true` for the build workers; do not remove it.
- The terminal UI needs a real terminal. In scripts and containers pass `--no-tui`.
- `.github/workflows/release-build.yml` runs only on `v*` tags, which agents do not create. CI
  does not run on pull requests from forks.
