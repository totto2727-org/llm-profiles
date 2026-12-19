# llm-profiles

Contributor guidance for the `llm-profiles` Rust library. Consumer usage belongs in [README.md](./README.md).

## Commands

Run from the repository root inside `nix develop` (or `nix develop --command just ci`). Rustup selects the toolchain from `rust-toolchain.toml`.

- `just fix` — apply `rustfmt` and supported Clippy fixes.
- `just check` — check formatting and strict Clippy with all features.
- `just build` / `just test` — build or test with all features enabled.
- `just ci` — run the full local validation gate.
- `just publish-dry-run` — package and verify the crate locally from a clean checkout without uploading.
- `nix flake check --all-systems --no-build` — evaluate all dev-shell outputs.

## Architecture and rules

- Keep filesystem and environment discovery at the loading boundary; select providers only via an explicit config path or home-directory default (no implicit project-directory discovery).
- Keep provider settings independent of consumer UI, prompts, GlossShift, or GPUI (preserve both no-feature and `rig`-feature builds). `ProviderAdapter` builds the underlying client only; consumers build agents and apply streaming/timeout policies.
- Validate URL, path, header, credential-reference, and timeout invariants before constructing resolved providers.
- Never read real user credentials in tests (use temporary paths and placeholders). Preserve existing files on template init, keep credential files mode `0600` on Unix, and never expose secrets in `Debug`, error chains, or TOML diagnostics.
- Do not add CLI entry points, `package.nix`, Nix package/overlay outputs, or FlakeHub workflows.

## Publication

Read [docs/publishing.md](./docs/publishing.md) before changing crates.io publishing. Publishing runs on pushes to `main` via the `crates-io` GitHub environment; keep shared Nix CI actions on `@main` and never treat a local dry run as proof of registry permissions.
