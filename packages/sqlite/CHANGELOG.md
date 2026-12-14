# @typesql/sqlite

## 10.0.0

### Patch Changes

- Updated dependencies:
  - @typesql/core@10.0.0

## 9.2.1

### Patch Changes

- Updated dependencies:
  - @typesql/core@9.2.1

## 9.2.0

### Patch Changes

- Updated dependencies:
  - @typesql/core@9.2.0

## 9.1.0

### Patch Changes

- Updated dependencies:
  - @typesql/core@9.1.0

## 9.0.1

### Patch Changes

- On node:sqlite and bun:sqlite, a query of several statements, such as `sql.as("INSERT …; DELETE …")`, is an error. Before, only the first statement ran.

- Updated dependencies:
  - @typesql/core@9.0.1

## 9.0.0

### Patch Changes

- The README calls the renamed query methods of `@typesql/core` (`exec()`, `execTakeFirst()`, `execTakeFirstOrNone()`, `execCount()`); the package's own API is unchanged.

- Updated dependencies:
  - @typesql/core@9.0.0

## 8.2.0

### Patch Changes

- Updated dependencies:
  - @typesql/core@8.2.0

## 8.1.0

### Patch Changes

- Updated dependencies:
  - @typesql/core@8.1.0

## 8.0.0

### Patch Changes

- Uses the renamed dialect values of `@typesql/core` (`postgresDialect`, `sqliteDialect`, `mysqlDialect`, `mariadbDialect`); the package's own API is unchanged.

- Updated dependencies:
  - @typesql/core@8.0.0

## 7.7.1

### Patch Changes

- Updated dependencies:
  - @typesql/core@7.7.1

## 7.7.0

### Patch Changes

- Updated dependencies:
  - @typesql/core@7.7.0

## 7.6.0

### Patch Changes

- Updated dependencies:
  - @typesql/core@7.6.0

## 7.5.0

### Patch Changes

- Updated dependencies:
  - @typesql/core@7.5.0

## 7.4.1

### Patch Changes

- Updated dependencies:
  - @typesql/core@7.4.1

## 7.4.0

### Minor Changes

- `sql.transaction()` rejects while a transaction is open on the same connection (a pg `Client` or `PoolClient`, a mysql2 or mariadb connection, a postgres.js `ReservedSql`, a SQLite database), including one on the outer `sql` inside a transaction. Before, overlapping calls on PostgreSQL and MySQL shared one transaction, so the first `COMMIT` also committed the second one's writes, and on SQLite they waited in a queue, where one on the outer `sql` never ended. Use `tx` inside a transaction, wait for the other to end, or use a pool. mysql2 and mariadb connections now use their own `beginTransaction()`, `commit()` and `rollback()`. In `@typesql/core/adapter`, `exclusiveTransaction` replaces `serialTransaction`.

### Patch Changes

- Updated dependencies:
  - @typesql/core@7.4.0

## 7.3.0

### Patch Changes

- Updated dependencies:
  - @typesql/core@7.3.0

## 7.2.0

### Patch Changes

- Updated dependencies:
  - @typesql/core@7.2.0

## 7.1.0

### Patch Changes

- The introspection `main(argv, io?)` takes an `io` with any of `stdout`, `stderr`, `cwd` and `env`, the process's by default. `typesql introspect` reports a failed connection as `cannot connect to PostgreSQL: …` (or MySQL).

- The schema files of `typesql migrate generate` and `typesql introspect --dialect sqlite` give the hidden columns of a virtual table (FTS5's table-named column and `rank`) `hasDefault: true`, as the schema a migration leaves does: an INSERT without a column list leaves them out.

- `typesql introspect` keeps a table whose name starts like a virtual table's, such as `docs_archive` next to an FTS table `docs`: shadow tables are the ones SQLite reports as such (SQLite 3.37 or later).

- `typesql introspect --dialect sqlite --exclude "a, b"` trims the spaces around each pattern, as the other dialects do.

- `typesql introspect --type-name`, `generateSource({ typeName })` and the Prisma generator's `typeName` reject a name that is not a TypeScript identifier (`typesql introspect` exits with 2) instead of writing a schema file that does not compile.

- Updated dependencies:
  - @typesql/core@7.1.0

## 7.0.1

### Patch Changes

- Updated dependencies:
  - @typesql/core@7.0.1

## 7.0.0

### Patch Changes

- Updated dependencies:
  - @typesql/core@7.0.0

## 6.2.0

### Patch Changes

- Updated dependencies:
  - @typesql/core@6.2.0

## 6.1.4

### Patch Changes

- The README links to the single SQLite page of the documentation.

- Updated dependencies:
  - @typesql/core@6.1.4

## 6.1.3

### Patch Changes

- Rebuilt with updated development dependencies, with no change in behavior.

- Updated dependencies:
  - @typesql/core@6.1.3

## 6.1.2

### Patch Changes

- The README examples pass values inline with `${sql.param(value)}` (and `tx.param(value)` in transactions) instead of positional arguments.

- Introspection reports unexpected schema rows with a clear error, and the introspect command prints thrown values that are not `Error` objects.

- Updated dependencies:
  - @typesql/core@6.1.2

## 6.1.1

### Patch Changes

- Updated dependencies:
  - @typesql/core@6.1.1

## 6.1.0

### Patch Changes

- Updated dependencies:
  - @typesql/core@6.1.0

## 6.0.3

### Patch Changes

- The READMEs no longer link to an online playground.

- Updated dependencies:
  - @typesql/core@6.0.3

## 6.0.2

### Patch Changes

- Updated dependencies:
  - @typesql/core@6.0.2

## 6.0.1

### Patch Changes

- Updated dependencies:
  - @typesql/core@6.0.1

## 6.0.0

### Patch Changes

- Updated dependencies:
  - @typesql/core@6.0.0

## 5.0.4

### Patch Changes

- Updated dependencies:
  - @typesql/core@5.0.4

## 5.0.3

### Patch Changes

- Updated dependencies:
  - @typesql/core@5.0.3

## 5.0.2

### Patch Changes

- Updated dependencies:
  - @typesql/core@5.0.2

## 5.0.1

### Patch Changes

- Updated dependencies:
  - @typesql/core@5.0.1

## 5.0.0

### Major Changes

- Query inference, migrations and database adapters share smaller implementations while retaining the supported SQL workflows.

### Patch Changes

- Updated dependencies:
  - @typesql/core@5.0.0

## 4.0.1

### Patch Changes

- Standardize installation instructions on pnpm and document packaged consumer validation.

- Build packages with the updated TypeScript toolchain and dependency type definitions.

- Updated dependencies:
  - @typesql/core@4.0.1

## 4.0.0

### Major Changes

- Remove `migrate(db, m)` and `MigrationSource`: run migrations with `createMigrator` from `@typesql/core/migration`, passing a `url` or `db`, or one connection as `execute: executor(client)`.

### Patch Changes

- Columns with different `Col` options are no longer assignable to each other: `Col<"int8", { nullable: true }>` to `Col<"int8">`, or a SQLite column with `rowid`, `generated`, `hidden` or `position` to one without. Nor is an `sql` for one schema, type map, plugin list or dialect assignable to one for another: `const sql: Sql<DB, DefaultTypeMap> = createSql<OtherDB>(postgres)` is an error.

- Updated dependencies:
  - @typesql/core@4.0.0

## 3.0.0

### Patch Changes

- Updated dependencies:
  - @typesql/core@3.0.0

## 2.0.1

### Patch Changes

- Updated dependencies:
  - @typesql/core@2.0.1

## 2.0.0

### Patch Changes

- Updated dependencies:
  - @typesql/core@2.0.0

## 1.1.0

### Patch Changes

- `@typesql/core`, `@typesql/pg`, `@typesql/postgres`, `@typesql/kysely`, `@typesql/drizzle`, `@typesql/prisma`, `@typesql/sqlite` and `@typesql/cli` now share one version number and are released together: install them all at the same version.

- Updated dependencies:
  - @typesql/core@1.1.0

## 0.1.3

### Patch Changes

- Updated dependencies:
  - @typesql/core@1.0.1

## 0.1.2

### Patch Changes

- Use Col flags instead of the removed Nullable and Generated helpers in schema types and examples.

- Update the README Playground examples to write columns with Col options instead of the removed Nullable and Generated helpers.

- Updated dependencies:
  - @typesql/core@1.0.0

## 0.1.1

### Patch Changes

- Stop introspection from marking an INTEGER PRIMARY KEY DESC column as the rowid alias, which SQLite doesn't make it.

- Prepare a sql.prepare() query once, on its first execution, and reuse the statement instead of preparing it on every call.

- Fix the README Playground links, which opened with module resolution that ignores package exports and showed no TypeSQL errors or types.

- Updated dependencies:
  - @typesql/core@0.10.1

## 0.1.0

### Minor Changes

- Replace rowKeys options with CasePlugin while retaining bigint configuration.

### Patch Changes

- Updated dependencies:
  - @typesql/core@0.10.0

## 0.0.4

### Patch Changes

- Updated dependencies:
  - @typesql/core@0.9.2

## 0.0.3

### Patch Changes

- Prepares each execution directly without retaining a statement cache.

- Updated dependencies:
  - @typesql/core@0.9.1

## 0.0.2

### Patch Changes

- Updated dependencies:
  - @typesql/core@0.9.0

## 0.0.1

### Patch Changes

- Adds SQLite. `createSql<DB>(sqlite)` from `@typesql/core/sqlite` types SQLite statements with SQLite's grammar, type affinity, nullability and result column names, and `migrations()` derives the schema from SQLite DDL. Schemas can declare functions (`$functions`, `Sig`, an augmentable `FunctionCatalog`), JSON documents (`Json<T>`), literal-typed columns (`Typed<"text", T>`) and `Col` flags for column position, `INTEGER PRIMARY KEY`, generated and hidden columns; a misspelled table, column or function suggests the closest name, and the type cache serves SQLite statements too. The new `@typesql/sqlite` package runs queries on node:sqlite, better-sqlite3 and bun:sqlite (`createSql<DB>(db)`, savepoint transactions, `{ bigint: true }`, `migrate(db, m)`). The Kysely, Drizzle and Prisma packages accept `createSql(sqlite, db)`, converting their SQLite schemas (`FromKyselySqlite`, `FromDrizzleSqlite`, `FromPrismaSqlite`, `PrismaSqliteTypeMap`), and the `typesql-prisma` generator writes a SQLite schema for the `sqlite` provider. Editor completions work in SQLite statements. Breaking: the `typesql` command moves from `@typesql/pg` to the new `@typesql/cli`, where `typesql introspect --dialect postgres|sqlite` reads a PostgreSQL database (the default) or a SQLite file (`--db app.db`); `@typesql/pg/introspect` and `@typesql/sqlite/introspect` export the introspection and `main`. The `sql` function, projections and write helpers are now shared by all dialects: `Dialect` gains `valuesDefault` (`sql.values()` throws instead of writing `DEFAULT` without it), and `@typesql/core/adapter` adds `positional`, `splitParams`, `paramNumbers` and `sqliteValue` for drivers that bind positional parameters.

- Updated dependencies:
  - @typesql/core@0.8.1
