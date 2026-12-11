# Whydah-StatisticsService

## Purpose
Reporting and statistics backend service for Whydah. Collects, stores, and serves usage statistics data about user activities, login events, and application usage within a Whydah installation.

## Tech Stack
- Language: Java 21
- Framework: Jersey, Jetty, Spring
- Build: Maven
- Key dependencies: Whydah-Java-SDK, Valuereporter, Constretto

## Architecture
Standalone microservice with embedded database support. Collects statistics from Whydah services, stores them in a relational database (embedded or external), and exposes REST APIs for querying statistics data. Pairs with Whydah-StatisticsDashboard for visualization.

## Key Entry Points
- `application_override.properties` - Configuration overrides
- REST API for statistics queries
- `pom.xml` - Maven coordinates: `net.whydah.service:Whydah-StatisticsService`

## Development
```bash
# Build
mvn package

# Setup (embedded database)
# Set jdbc.setupNewDb=true in application_override.properties

# Run
java -jar target/Whydah-StatisticsService-*.jar
```

## Domain Context
Whydah IAM analytics backend. Collects and persists usage statistics from the Whydah ecosystem, providing the data layer for the StatisticsDashboard and enabling operational reporting on user activity patterns.

## Repo Facts
- Default branch: `master`.
- Current real version as of 2026-12: `2.31.37-SNAPSHOT` (from `pom.xml`).

## Load-bearing gotchas
These are too important to leave to opt-in skills — read before touching the relevant area.

1. **`SecurityFilter`'s auth check is dead code.** Every request to `/observe/*` passes through completely unauthenticated at this layer — the `doFilter` method hardcodes `statusCode = null` instead of calling its own `authenticateAndAuthorizeRequest(...)`, and the filter isn't even wired into `web.xml` or annotated to be picked up by Jetty's servlet scanner. Do not assume any endpoint here enforces STS token checks. Detail: `.claude/skills/whydah-statisticsservice-security-filter-dead-code/SKILL.md`.
2. **`flyway.version` is pinned to `9.22.3` on purpose — do not bump it.** Renovate is disabled org-wide for `org.flywaydb:**` (see `renovate.json`) because `valuereporter` ships a jar-with-dependencies that bundles Flyway 9.22.3; a newer Flyway here collides with that copy in the shaded uber-jar and the service dies at startup (`IncompatibleClassChangeError` on `CoreErrorCode`/`ErrorCode`). This exact mistake broke prod in 2.31.14 (Aug 2026). Before ever bumping Flyway, check what version is bundled inside `valuereporter`'s current artifact. Detail: `.claude/skills/whydah-statisticsservice-flyway-version-pin/SKILL.md`.
3. **`knowledge.yaml` is known stale relative to `pom.xml`.** Its `version` field lags the real release version, and the `units[].path` fields are not reliable pointers — treat `pom.xml` as the source of truth for version, and don't navigate by `knowledge.yaml` paths, until the manifest is regenerated.

## Skills
Topic-specific knowledge for this repo lives in `.claude/skills/` (13 skills as of 2026-12: Jetty bootstrap/health, Constretto/embedded-DB selection, dual config-loading paths, migration dialect selection, multi-release-jar shade workaround, test-suite quirks, EC2 deploy scripts, manual DB provisioning scripts, appassembler Windows service, KCP signing workflow, Valuereporter delegation, plus the security-filter and flyway items above). Browse that directory for the full list and descriptions rather than assuming this file enumerates them.

For the cross-service Whydah picture, see the `whydah-support-services` skill, plus the finer-grained `whydah-statisticsservice-*` skills listed above as they get added.
