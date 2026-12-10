# Review guide: netix-simulator

## What this is
Public (Apache-2.0) thin binary crate. `src/main.rs` builds a `SimRegistry` with the BACnet, Modbus and OPC UA simulator adapters and hands control to `sim_core::run`; config loading, the simulation engine, the TUI and the protocol servers all live in netix-protocol-core, pinned by git tag. The README says it plainly: adding a protocol is a change in that repo, not this one.
There is no tenant model, no stored secrets and no network writes beyond serving simulated devices. The worst failures are a protocol-core pin that drifts or pulls republisher-side code, and a broken `--emit-republisher-config` output that netix-republisher then loads.

## Map
- `src/main.rs` `build_registry`, `--emit-republisher-config` branch, `fatal`, `main`
- `build.rs` Windows icon and version resource only
- `Cargo.toml` the four netix-protocol-core crates (`sim-core`, `proto-bacnet`, `proto-modbus`, `proto-opcua`) at one tag
- `.cargo/config.toml` `git-fetch-with-cli`; `rust-toolchain.toml`
- `Dockerfile.stage` headless image; `.github/workflows/ci.yml` fmt, clippy, build, test; `.github/workflows/release-build.yml` per-target binaries on tags
- `NOTICE` third-party licences (MPL-2.0 OPC UA crates)
- Never review line by line: `Cargo.lock`

## Invariants
- INV-1 All four netix-protocol-core crates use the same immutable `tag = "vX.Y.Z-core"`, never `branch`, `rev` without a tag, or a path, and `Cargo.lock` moves to that tag's commit in the same PR. Why: mixed pins give two copies of `sim-core` types that do not unify, and a branch pin lets `cargo update` pull unreleased breaking changes (security fixes were pinned by tag in commit ceaa6c4 and PR #22). Check: `rg -n "netix-protocol-core" Cargo.toml`; `rg -n "netix-protocol-core\?tag=" Cargo.lock` shows one tag.
- INV-2 Adapters are depended on with `features = ["sim"]` only, and nothing turns on `republish-core`'s `gui` feature. Why: `republish` compiles each adapter's client-side poll code (BACnet, Modbus and OPC UA clients) into a simulator that never polls, and `gui` would pull iced into the headless binary and its Docker image. `sim-core` already depends on `republish-core` without default features for `emit_republisher_config`; that is expected. Check: `rg -n "features" Cargo.toml`; `rg -n 'name = "iced' Cargo.lock` stays empty.
- INV-3 Protocol logic stays in netix-protocol-core. This repo adds a protocol with one `register_sim` call in `build_registry` plus its dependency line, after the adapter is tagged there. Why: the simulator and republisher must speak the same adapter version; code forked here drifts from the republisher. Check: new modules under `src/` or protocol code in `src/main.rs`.
- INV-4 `--emit-republisher-config` writes the file and exits before the logger, TUI or any socket starts, and its default broker host stays the placeholder `REPLACE_WITH_PLATFORM_MQTT_HOST` unless `REPUBLISHER_MQTT_HOST` is set. Why: the output is loaded as-is by netix-republisher; a real default host would ship plants pointing at a broker nobody chose. Check: the `emit_republisher_config` branch in `src/main.rs`.
- INV-5 Fatal errors go through `fatal`, which prints and, on Windows, waits for Enter. No `.unwrap()`/`.expect(` on config or startup paths in `src/main.rs`. Why: the Windows release is double-clicked; a panic closes the console before the user reads why. Check: added `unwrap(`/`expect(` in `src/main.rs`.
- INV-6 `.cargo/config.toml` keeps `git-fetch-with-cli = true`. Why: the self-hosted build workers fetch the git dependencies only through the Git CLI (commit 6a564e6). Check: any `-` line in that file.

## Quality checks
- Q-1 A core bump that changes `sim_core::run`, `parse_args`, `bootstrap_config`, `build_simulation` or `emit_republisher_config` signatures updates `src/main.rs` in the same PR and builds with `--locked`.
- Q-2 A new third-party licence reached through a core bump (anything beyond Apache-2.0, MIT and the MPL-2.0 already listed) gets a `NOTICE` entry.
- Q-3 `Dockerfile.stage` keeps a non-root user, `--locked`, and `--no-tui --config /config/config.yaml`; the TUI needs a terminal the container does not have.
- Q-4 README run instructions and the protocol list stay in step with `build_registry`.
- Q-5 Comments are single-line (PR #11 collapsed multi-line comments).

## Cross-repo contracts
- netix-protocol-core provides every type used here: `SimRegistry`, `register_sim`, `sim_core::run`, `emit_republisher_config`. Its changes land and are tagged first; this repo then bumps the tag, in the same release as netix-republisher where the emitted config shape changed.
- The emitted republisher config carries `sim_config_checksum` and BACnet device keys computed in core; netix-republisher reports drift when they disagree, so a core bump here and there should move together.

## Verify
`rust-toolchain.toml` says `stable`. CI runs these; the first build fetches netix-protocol-core over git.
- `cargo fmt --all -- --check`
- `cargo clippy --locked --all-targets -- -D warnings`
- `cargo build --locked` and `cargo test --locked` (this crate has no tests of its own; the gate is that it builds against the pinned core)
- `cargo tree --locked -e normal | grep -w iced` must print nothing (INV-2)
- `cargo run --locked -- --no-tui` serves the sample config headless

## Do not flag
- `Cargo.lock` churn that accompanies a core bump.
- `.expect(` in `build.rs`: build-time only, Windows only.
- `pause_on_fatal_error` on Windows: deliberate for the double-click binary.
- MPL-2.0 OPC UA crates: covered in `NOTICE`.
- No `[patch.crates-io]` for `bacnet-transport` here: the broadcast-port patch only matters on the republisher side.
