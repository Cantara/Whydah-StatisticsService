---
name: whydah-statisticsservice-valuereporter-delegation
description: Explains that nearly all REST endpoints and business logic in Whydah-StatisticsService live in the external org.valuereporter:valuereporter jar, not in this repo's own source — this repo only bootstraps Jetty/Spring and provides a health check. Use this when adding or debugging a REST endpoint here, when reading web.xml's Jersey package scan, or when you notice net.whydah.statistics.rest is referenced but doesn't exist as a package.
---

# Whydah-StatisticsService: the REST logic isn't in this repo

## The one fact that explains the whole codebase

`src/main/resources/webapp/WEB-INF/web.xml` configures the Jersey servlet to scan two
packages for REST resources:

```xml
<!-- Updated to scan all valuereporter packages, not just org.valuereporter.rest -->
<param-value>org.valuereporter,net.whydah.statistics.rest</param-value>
```

`org.valuereporter` is the external dependency (`org.valuereporter:valuereporter:2.1.12`,
declared in `pom.xml`) — that's where the actual `@Path` resource classes live: statistics
ingestion, querying, activities, observations. `net.whydah.statistics.rest` is this repo's
*own* namespace for custom endpoints — **and it does not exist**. There is no
`src/main/java/net/whydah/statistics/rest/` directory at all. The scan entry is there for
future custom endpoints that have never been written.

Don't go looking in this repo for the statistics REST API's business logic — it isn't
here. If you need to know what an endpoint actually does, you need the `valuereporter`
jar's sources/javadoc, not this repo.

## What this repo's own source actually is

Everything under `src/main/java/net/whydah/statistics/` (no `rest` subpackage) is just
bootstrap/glue, not API logic:

- `Main.java` — hand-rolled Jetty 11 `Server` + `WebAppContext` bootstrap. Also calls
  `new EmbeddedDatabaseHelper(resources).initializeDatabase()` and, if using a non-embedded
  DB, `new DatabaseMigrationHelper(resources).upgradeDatabase()` (Flyway) — both classes
  are from `org.valuereporter.helper`, not local. `start()` wires a `HandlerCollection` of
  `{context, DefaultHandler, requestLogHandler, new HealthHandler()}`.
- `HealthHandler.java` / `HealthReport.java` — a hand-written Jetty `AbstractHandler`
  (**not** a Jersey resource) that intercepts `GET /reporter/health` directly, bypassing
  the whole Jersey/`web.xml` dispatch. `CONTEXT_PATH` is `/reporter` (see `Main.DEFAULT_PORT_NO`
  and `Main.CONTEXT_PATH`), so the real health URL is `http://host:port/reporter/health`.
- `Configuration.java` — thin Constretto wrapper (`classpath:application.properties` +
  `file:./application_override.properties`), only consumed by `PropertiesHelper.findProperties()`.
- `PropertiesHelper.java` — note `findHttpPort()` falls back to
  `org.valuereporter.Main.DEFAULT_PORT_NO` (the *jar's* `Main` class) when
  `jetty.http.port` is unset — **not** this repo's own `net.whydah.statistics.Main.DEFAULT_PORT_NO`
  (`= 4901`), which is a separate, apparently-dead constant. Two different `Main.DEFAULT_PORT_NO`
  constants exist in the classpath; only the external one is actually consulted here.
- `security/SecurityFilter.java` — a Spring `@Component` Jetty `Filter` whose
  `doFilter()` currently never calls `authenticateAndAuthorizeRequest()` — that method is
  dead code behind a `// FIXME BLI original code:` comment, so the filter passes every
  request through unauthenticated right now. (Separate concern from the delegation topic,
  but easy to misread as "security is enforced here" when it isn't yet wired up.)

So: no Jersey `@Path` classes, no business logic, no persistence code of its own for
whatever `org.valuereporter` persists — just process bootstrap, DB migration triggering,
one hardcoded health endpoint, and an unused security filter.

## The Flyway version pin is load-bearing

`pom.xml` pins `flyway.version` to `9.22.3` right next to `org.valuereporter` `2.1.12`,
with this comment preserved verbatim because it documents a real failure mode:

```
MUST match the flyway.version bundled inside the org.valuereporter:valuereporter
jar-with-dependencies. A newer Flyway here is merged with Valuereporter's copy by
the shade plugin and the startup fails with
IncompatibleClassChangeError: CoreErrorCode can not implement ErrorCode.
```

If you ever bump `org.valuereporter`, check what Flyway version its jar-with-dependencies
bundles and match `flyway.version` to it — don't just bump Flyway independently, and don't
assume Maven dependency mediation protects you here; the shade plugin merges both copies
at the class level.

## Endpoint map (as claimed by this repo's own startup banner, not independently verified against the jar)

`Main.reportExposedUrls()` logs these on startup — useful as a map of what *should* exist
under `org.valuereporter`'s scan, but these are log strings written by this repo's author,
not something confirmed by reading `valuereporter` 2.1.12's actual resource classes (that
jar's sources aren't in this checkout or in the local `~/.m2` cache):

- `/reporter/health` — the hardcoded `HealthHandler`, bypasses Jersey entirely
- `/reporter/observe/*` — Jersey dispatch root (`web.xml` servlet-mapping)
- `/reporter/observe/statistics/*`, `/reporter/observe/activities/*`,
  `/reporter/observe/observations/*` — presumed `org.valuereporter` resources
- `/reporter/observe/status`, `/reporter/observe/info` — presumed Spring/management endpoints

If you need to confirm one of these exists and what it accepts, pull the
`org.valuereporter:valuereporter:2.1.12` jar and inspect its `@Path` classes directly —
don't trust the log strings as a contract.
