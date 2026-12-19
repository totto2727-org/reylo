# Working on Reylo

Maintainer guide for the SQLite and HCL fork (`@totto2727/reylo` and `@totto2727/reylo-sqlite`). Read `AGENTS.local.md` when present (it takes precedence). Consumer setup belongs in [README.md](README.md).

## Maintained scope

- Build and publish only `@totto2727/reylo` and `@totto2727/reylo-sqlite`. Do not restore Postgres, MySQL, or DuckDB npm packages, local Rust engine sources, or framework example projects.
- Shared TypeScript dialect branches stay only to reduce upstream merge conflicts; they do not expand supported packages.
- Agree any change to `spec/type-descriptor.ts` with a maintainer first.
- Effect integration (`@totto2727/reylo/effect`) stays optional (`tests/effect-optional.test.ts`), uses a Layer-provided single-query `QueryExecutor` (batches stay in the application), and uses `Data.TaggedError` with a required original `cause` (`tests/effect.test.ts`).
- Record fork-specific behavior, operational impact, and exact upstream base hash in [docs/upstream-differences.md](docs/upstream-differences.md).

## Commands

Use `nub` 0.9.6 on Node 24+ (via `nix develop`; keep the `ci` shell empty because CI installs Nub via its setup action). Run tests through `nub` so the Temporal API is available.

```sh
nub install
nub run typecheck
nub run test
nub run build
```

For full integration tests, install fixtures and recreate their package links (which `nub install` clears):

```sh
(cd lab/drivers && nub install)
(cd lab/jest && nub install)
mkdir -p lab/jest/node_modules/@totto2727
ln -sfn ../../../.. lab/jest/node_modules/@totto2727/reylo
ln -sfn ../../../../packages/sqlite lab/jest/node_modules/@totto2727/reylo-sqlite
```

- Examples link `dist/reylo` and `dist/sqlite` via `link:`; run `nub run build` before installing or after changing `src/`. Do not switch to `file:` dependencies.
- Keep `packages: [.]`, explicit `allowBuilds`, and `strictDepBuilds: true` in each `pnpm-workspace.yaml` (and `strictDepBuilds=true` in `.npmrc`).
- Inspect skipped tests and report missing prerequisites (e.g., optional Atlas parity requires `atlas` on `PATH`).

## Upstream engines and versioning

- Analysis uses published upstream `@reylosql/engine-*` optional dependencies at `0.7.0`. Keep optional dependencies enabled; do not auto-select local `target/` binaries (`REYLO_ENGINE_PATH` is an explicit override only).
- Follow upstream published releases by default, keeping root, `packages/sqlite`, and peer versions equal (approved fork patch: `0.7.1` with upstream engine `0.7.0`). Sync against published releases, not unreleased `main`.

## Documentation and releases

- Update `skills/using-reylo/` and `examples/` with user-visible changes. Keep Markdown paragraphs and list items on one line without hard wrapping.
- Use Conventional Commits with lowercase imperative subjects (max 72 chars). Do not commit temporary notes or generated test databases.
- Read [docs/publishing.md](docs/publishing.md) for release changes; keep publication on pushes to `main` and retain the upstream Nub build.
