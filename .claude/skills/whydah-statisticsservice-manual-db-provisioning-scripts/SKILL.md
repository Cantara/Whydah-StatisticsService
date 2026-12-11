---
name: whydah-statisticsservice-manual-db-provisioning-scripts
description: Explains that db/manual/{create_database,create_user,create_tables}.sql and db/intialize_new_database[-monetdb].sql under src/main/resources are hand-run DBA provisioning scripts outside Flyway's lifecycle — not picked up by DatabaseMigrationHelper, not versioned like src/main/resources/db/migration/V*.sql — and that the -monetdb variant targets a dropped backend with no remaining driver in pom.xml. Use this before editing, deleting, or "cleaning up" any file directly under src/main/resources/db/ or db/manual/, before assuming any db/*.sql file runs automatically at startup, or when provisioning a fresh external (non-embedded) database for this service.
---

# Manual DB provisioning scripts (not Flyway-managed)

## The split

`src/main/resources/db/migration/` (plus its `hsqldb/` subfolder) holds the versioned,
Flyway-applied migrations (`V1__Create_Tables.sql` … `V5__ObservedIntervalKeys.sql`,
and `old-V4__alter_to_varchar.sql` as a superseded copy kept for reference). These run
automatically: `Main.java` calls `new DatabaseMigrationHelper(resources).upgradeDatabase()`
when `useLocalDatabase(resources)` is true (i.e. `jdbc.useEmbedded=false`) **and**
`DatabaseMigrationHelper.isFlywaySupported(resources)` — both from the external
`org.valuereporter:valuereporter` jar (see the sibling
`whydah-statisticsservice-flyway-version-pin` skill for that dependency's version-pin
trap; this skill doesn't repeat that ground).

Two directories sit right next to that Flyway tree but are **never touched by
Flyway or by any code path in this repo**:

- `src/main/resources/db/manual/create_database.sql`, `create_user.sql`, `create_tables.sql`
- `src/main/resources/db/intialize_new_database.sql` and `intialize_new_database-monetdb.sql`
  (note the repo's actual typo — "intialize", not "initialize" — when grepping or linking)

Nothing in `Main.java`, `pom.xml`, or anywhere else under `src/` references these four
`db/manual/*` files or the two `db/intialize_*` files. They exist purely as copy-pasteable
scripts for a human DBA to run by hand against a target MySQL/MariaDB server before the
app ever starts — a separate lifecycle, separate owner (DBA, not the app/Flyway), from the
versioned migrations.

## What each one actually does

- `db/manual/create_database.sql` — one line, `CREATE DATABASE ValueReporter;`
- `db/manual/create_user.sql` — creates the `vrAdmin` (admin) and `vr` (app) MySQL users,
  matching `admin.connection.username`/`jdbc.username` in `application.properties`
- `db/manual/create_tables.sql` — a **hand-maintained, out-of-band copy** of the schema:
  `ObservedMethod`, `ObservedKeys`, `ObservedInterval` with seed rows. This duplicates (and
  can drift from) whatever `db/migration/V*.sql` actually produces — don't treat it as the
  source of truth for current schema shape, and don't "sync" it automatically assuming it's
  generated.
- `db/intialize_new_database.sql` — despite the generic name, this is **MS SQL Server**-specific
  (`USE master`, `sysdatabases`, `syslogins`, `GO` batch separators, `sp_addrolemember`).
  There is no `mssql-jdbc`/`sqljdbc` driver anywhere in `pom.xml`, so this targets a backend
  the project cannot currently connect to with its own dependencies.
- `db/intialize_new_database-monetdb.sql` — MonetDB-specific syntax (`CREATE SCHEMA
  valuereporter AUTHORIZATION vrAdmin`, `ALTER USER ... SET SCHEMA`, `GENERATED ALWAYS AS
  IDENTITY`). `pom.xml` has no MonetDB JDBC driver dependency at all (only
  `mariadb-java-client` plus HSQLDB for the embedded path) — this is a vestigial leftover
  from an abandoned DB backend, not a currently supported option. Don't read its presence
  as evidence MonetDB is, or ever will be, wired up; don't extend it when adding a new
  table, and flag it for removal rather than "fixing" it if it comes up in a cleanup pass.

## Practical implications

- Provisioning a fresh **external** (non-embedded) database for this service is a manual,
  two-step human process: run `db/manual/create_database.sql` + `create_user.sql` (or the
  SQL Server variant `db/intialize_new_database.sql`) by hand against the target server
  first, *then* start the app so Flyway's `db/migration/V*.sql` lays down the real schema.
  `db/manual/create_tables.sql`'s own `CREATE TABLE` statements are not meant to be run in
  that path — they're a fallback/reference copy, not a required step.
- If you're asked to "clean up unused SQL files" or "why do we have two schema definitions,"
  these files are the answer — they're intentionally outside the Flyway tree, not dead code
  to merge into `db/migration/`.
- The embedded-DB path (`jdbc.useEmbedded=true`, the default in both
  `application.properties` and `config_override/application.properties`) never reaches any
  of this — `EmbeddedDatabaseHelper.initializeDatabase()` handles HSQLDB directly, and the
  Flyway branch in `Main.java` is skipped entirely (`useLocalDatabase()` returns false).
