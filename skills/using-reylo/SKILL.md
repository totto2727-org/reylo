---
name: using-reylo
description: Set up and use the SQLite/HCL Reylo fork with typed SQL imports, local schema analysis, and native SQLite execution.
---

# Using the SQLite/HCL Reylo fork

Use this skill when adding typed SQL imports to an application consuming `@totto2727/reylo`. This fork maintains only `@totto2727/reylo` and `@totto2727/reylo-sqlite` (do not install Postgres, MySQL, or DuckDB engines). Unconstrained JSON values use `Json`; typed JSON helpers use `AsJson<T>`. Keep optional dependencies enabled (do not pass `--omit=optional`) so the pinned upstream `0.7.0` native engine installs, or set `REYLO_ENGINE_PATH` explicitly.

## Setup

Use Node 24+ and TypeScript 7.1 with content mapper support, installing both fork packages at the same version (e.g., `0.7.1` with upstream engine `0.7.0`):

```sh
nub add @totto2727/reylo
nub add -D @totto2727/reylo-sqlite typescript@7.1.0-beta
```

Add `contentMappers` in `tsconfig.json`:

```json
{
  "contentMappers": [
    { "package": "@totto2727/reylo", "extensions": [".sql", ".reylo.yaml", ".reylo.yml"] }
  ]
}
```

Type-check with `tsc --noEmit --runExternalCode`. At runtime, preload `@totto2727/reylo/register` (`node --import @totto2727/reylo/register` or `"preload": ["@totto2727/reylo/register"]` in `nub.jsonc`). See [examples](../../examples/README.md).

## Analysis source

Configure `direct_url` in `.reylo.yaml` (or `DATABASE_URL` in env/`.env`):

- SQLite database (must already contain its schema): `direct_url: file:./app.db`
- Atlas HCL (no database or Atlas binary required): `direct_url: hcl:./schema.hcl`

The HCL adapter supports static SQLite `main` schemas and rejects dynamic expressions or invalid references. HCL is analysis-only—never pass `hcl:` to a database driver, and keep runtime migrations consistent with the HCL file.

## Import and execute queries

Write one statement per `.sql` file using named parameters (`:id`):

```ts
import { DatabaseSync } from "node:sqlite";
import getUser from "./get_user.sql";

const db = new DatabaseSync("app.db");
const user = getUser.runSync(db, { id: 1 });
db.close();
```

Use `.runSync()` for synchronous drivers and `.run()` for async drivers. Do not hand-write duplicate query types; primary/unique lookups return `Row | null` and multi-row queries return `Row[]`.

## Effect-native execution

Use `@totto2727/reylo/effect` (requires Effect 4, optional for ordinary users) to run single queries through a Layer-provided `QueryExecutor`:

- Capture `QueryExecutor` once via `yield* makeQueryRunner` during service construction and keep the client resource scope alive.
- Errors are `Data.TaggedError` values with a required original `cause` for `yield*` and `Effect.catchTag`.
- Keep native batches and transactions in the application. See [docs/effect.md](../../docs/effect.md).

## Native driver execution

For driver-owned transactions or batches, use the Standard Query interface (`getUser["~standard"].query`):

```ts
const standard = getUser["~standard"].query;
const rows = db.prepare(standard.text).all(...standard.encode({ id: 1 }));
```

`.encode()` validates inputs and returns bound parameters; pass raw array rows to `.decode()` if you need decoding and cardinality checks.

## Verification

After changing SQL or schema inputs, run the application's type check and query tests (covering valid execution and invalid parameter rejection). For HCL sources, verify runtime migrations separately.
