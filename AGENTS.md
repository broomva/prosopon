# Prosopon

## What this repo is

A Rust-native **display server for AI agents**. The outward-facing `Pneuma<B=L0ToExternal>` boundary of the Life Agent OS. Sibling of Sensorium (`Pneuma<ExternalToL0>`).

Agents emit **semantic intent**; compositors render it to whichever surface the human is watching (text / 2D / 3D / shader / audio / spatial / tactile). Not a GUI — the protocol + runtime + reference compositors underneath every GUI.

## Before you change code

1. Read [`README.md`](README.md) for the mental model.
2. Read [`ARCHITECTURE.md`](ARCHITECTURE.md) for the layer/crate boundaries.
3. Scan the relevant RFC in [`docs/rfcs/`](docs/rfcs/) before touching the IR or compositor contract.
4. Run `make smoke` — the repo must be green before you start.
5. Scan `docs/conversations/` (when the bridge lands) for prior-session context.

## Common commands

```bash
make smoke          # cargo check + clippy + test
make test           # cargo test --workspace
make check          # cargo check + clippy only
make fmt            # cargo fmt
make control-audit  # smoke + fmt check (pre-push gate)

cargo run -p prosopon-cli -- demo        # in-repo demo render
cargo run -p prosopon-cli -- info        # versions
cargo run -p prosopon-cli -- schema scene  # publish IR schema as JSON
cargo run -p hello-prosopon              # minimal end-to-end example
```

## Conventions (inherit from Life)

- Rust 2024, MSRV 1.85, resolver = "2".
- `thiserror` for library errors, `anyhow` for apps.
- `tracing` for logs — never `println!`.
- `tokio` for async; `serde` for all serialization.
- Tests co-located (`#[cfg(test)] mod tests` at the bottom of each file).

## The control loop for every change

```
1. CHECK     — which .control/policy.yaml setpoints does this touch?
2. IMPLEMENT — smallest change that satisfies them.
3. MEASURE   — make smoke / make test.
4. VERIFY    — setpoints still green; no new `#[allow]`s without justification.
5. DOCUMENT  — update the RFC if the IR/contract changed; update CHANGELOG.
6. COMMIT    — conventional-commit style (`feat:`, `fix:`, `docs:`, …).
```

## Boundaries — what NOT to do

- **Do not add styling to `prosopon-core`.** No color, font, padding, icon names. Those belong to compositors.
- **Do not add tokio / async to `prosopon-core`.** The IR must be pure data — runnable from `no_std` consumers eventually.
- **Do not widen the `Pneuma` trait surface in this repo.** The canonical spec lives upstream in `core/life/docs/specs/pneuma-trait-surface.md`. Local deviations get flagged in RFC-0003.
- **Do not break the wire version silently.** Any change to `Envelope` or to the serialization shape of `ProsoponEvent` / `Scene` bumps `PROTOCOL_VERSION` or `IR_SCHEMA_VERSION`.

## What IS expected

- **New Intent variants** are free to add — `#[non_exhaustive]` covers forward compatibility. Document in RFC-0001 and the intent module docs.
- **New compositors** can live in separate crates (`crates/prosopon-compositor-<surface>/`). Implement `prosopon_runtime::Compositor`; publish a surface note in `docs/surfaces/`.
- **New codecs** go in `prosopon-protocol` as `Codec::<Variant>`.
- **Bridge crates** to MCP Apps / A2UI / AG-UI belong in `crates/prosopon-compat-*/` — they translate external IR into Prosopon IR.

## Key files for orientation

| Concern | File |
|---|---|
| IR shape | `crates/prosopon-core/src/intent.rs` |
| Scene root | `crates/prosopon-core/src/scene.rs` |
| Event stream | `crates/prosopon-core/src/event.rs` |
| Wire envelope | `crates/prosopon-protocol/src/lib.rs` |
| Runtime glue | `crates/prosopon-runtime/src/lib.rs` |
| Compositor trait | `crates/prosopon-runtime/src/compositor.rs` |
| Reference text compositor | `crates/prosopon-compositor-text/src/render.rs` |
| Pneuma binding | `crates/prosopon-pneuma/src/lib.rs` |

## When adding a new Intent variant

1. Add it to `crates/prosopon-core/src/intent.rs`. Document the variant.
2. Add a serde roundtrip test in the same file.
3. Handle it in `crates/prosopon-compositor-text/src/render.rs::render_intent` — the reference compositor must render *every* variant, even if just as a placeholder.
4. Update `docs/rfcs/0001-ir-schema.md` with the new variant and its semantics.
5. Add an SDK helper in `crates/prosopon-sdk/src/ir.rs` if it's a common pattern.
6. Bump `IR_SCHEMA_VERSION` in `crates/prosopon-core/src/lib.rs` only if the variant is non-additive (rare).

## When adding a new compositor

1. Create `crates/prosopon-compositor-<surface>/`.
2. Implement `prosopon_runtime::Compositor`.
3. Advertise capabilities accurately in `Capabilities { surfaces, max_fps, ... }`.
4. Add a surface note in `docs/surfaces/<surface>.md`.
5. Add a golden-file test for at least one fixture scene.

## Testing discipline

- Every public type in `prosopon-core` must have at least one serde roundtrip test.
- Every compositor must have a golden-file test against a fixture scene (see `crates/prosopon-compositor-text/tests/` — to be added in v0.2).
- `cargo test --workspace` is the gate; it must stay green.

## Commits and PRs

- **One logical change per commit.** Don't bundle a new Intent with a refactor.
- **PR title is conventional-commit.** Body includes: Summary, RFC impact (y/n + which), Test plan.
- **Never merge with failing CI.** If you disagree with a gate, update the gate in `.control/policy.yaml` in a separate PR.

## Publishing

- Every workspace crate inherits `version.workspace = true`. Bumps happen at the workspace level.
- `cargo publish -p <crate>` is always manual for now; automate in v0.2.

## Agent-authored changes

If you are an LLM working in this repo:
- Add the `🤖 Generated with [Claude Code](https://claude.com/claude-code)` trailer to PRs.
- Never merge your own PR without human review for this phase (v0.1.x).
- Keep diffs tight — prefer one PR per RFC section rather than sweeping rewrites.

## Relationship to the broader Broomva workspace

- **Life** (`../life/`) — aios-protocol, arcan, lago, autonomic, plexus, sensorium, vigil, …
- **Mission Control** (`../../apps/mission-control/`) — desktop compositor consumer; will emit/consume Prosopon envelopes once stabilized.
- **Prompter** (`../../apps/prompter/`) — teleprompter; consumes Prosopon text + signal updates.
- **Relay** (`../life/crates/relay/`) — remote session transport; will tunnel Prosopon envelopes.

## Related

- [`PLANS.md`](PLANS.md) — roadmap and near-term milestones.
- [`CONTROL.md`](CONTROL.md) — control-systems setpoints this repo enforces.

## License

Apache-2.0 (inherits Broomva default).
