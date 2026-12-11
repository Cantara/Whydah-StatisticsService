---
name: whydah-statisticsservice-flyway-version-pin
description: Explains why `flyway.version` in Whydah-StatisticsService's pom.xml is pinned to 9.22.3 and why Renovate is disabled for org.flywaydb:** — bumping Flyway without checking org.valuereporter's bundled copy first reproduces a prod-breaking IncompatibleClassChangeError. Use this before touching flyway.version, before approving/merging a Flyway bump PR, before re-enabling the disabled Renovate rule, or when triaging a startup crash mentioning CoreErrorCode/ErrorCode or flyway.core classes.
---

# Flyway version pin (do not bump without checking Valuereporter first)

## The constraint

`pom.xml` pins:

```xml
<org.valuereporter>2.1.12</org.valuereporter>
<!-- MUST match the flyway.version bundled inside the org.valuereporter:valuereporter
     jar-with-dependencies. A newer Flyway here is merged with Valuereporter's copy by
     the shade plugin and the startup fails with
     IncompatibleClassChangeError: CoreErrorCode can not implement ErrorCode. -->
<flyway.version>9.22.3</flyway.version>
```

and both `flyway-mysql` and `flyway-core` are declared with `${flyway.version}` (pom.xml, dependencies section, ~line 345-354).

`renovate.json` additionally hard-disables updates for the whole Flyway group:

```json
{
  "matchManagers": ["maven"],
  "matchPackageNames": ["org.flywaydb:**"],
  "enabled": false
}
```

with a `description` field that repeats the incident in full (same text as the pom comment, plus the fix date). That rule block lives in `renovate.json` at the project root — it's the only `packageRules` entry in the file.

## Why this isn't a normal "pin the version" gotcha

`org.valuereporter:valuereporter` (declared in `pom.xml` right after `Whydah-Java-SDK`, ~line 84-94) is published as a **jar-with-dependencies** — i.e. it already contains its own embedded copy of Flyway's classes, not just a POM dependency reference. This project's `maven-shade-plugin` (pom.xml ~line 517-574, no explicit relocation/exclusion for `org.flywaydb` in the `<filters>`/`<artifactSet>`) merges all dependency jars — including that embedded Flyway — into one uber-jar at package time.

If this project's own `flyway.version` resolves to a *different* Flyway than the one baked into Valuereporter's jar, the shade plugin's class-merge produces a jar with two incompatible versions of Flyway's API classes mixed together. The observed failure mode was a **classfile-level** incompatibility, not a missing-method one:

```
IncompatibleClassChangeError: class org.flywaydb.core.api.CoreErrorCode
    cannot implement interface org.flywaydb.core.api.ErrorCode
```

This happens at JVM class-loading time (CoreErrorCode trying to implement an ErrorCode interface definition that doesn't match what it was compiled against), so it isn't caught by `mvn test` — only by actually starting the shaded jar. **This broke production in version 2.31.14 (August 2026.)**

## What this means practically

- Don't bump `flyway.version` in isolation. Before changing it, you have to know what Flyway version is bundled inside whatever `org.valuereporter:valuereporter:${org.valuereporter}` jar is in use — there is no automated check for this in the build; it has to be checked by hand (e.g. unpack the valuereporter jar-with-dependencies and inspect the `org/flywaydb/core/api` classes it ships, or ask Valuereporter's maintainers which Flyway it embeds).
- Bumping `org.valuereporter` can *silently* change its bundled Flyway version too — the pin isn't just "don't touch flyway.version", it's "flyway.version and org.valuereporter are a matched pair."
- The Renovate rule's `enabled: false` is deliberate and load-bearing, not leftover config. Don't re-enable it as a cleanup/hygiene pass. The rule's own `description` says to re-enable "once Valuereporter stops publishing a fat main artifact" — that's the actual exit condition, not a time-based one.
- If you see `IncompatibleClassChangeError` involving `flywaydb` classes anywhere in this service's startup logs, check this pin and the `org.valuereporter` version together before looking anywhere else.
