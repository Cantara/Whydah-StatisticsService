---
name: whydah-statisticsservice-constretto-and-embedded-db-selection
description: Explains exactly how Whydah-StatisticsService loads its Constretto config (classpath application.properties layered with a CWD-relative file:./application_override.properties) and how jdbc.useEmbedded/jdbc.setupNewDb decide between the embedded HSQLDB and an externally-provided MariaDB/MySQL at startup. Use when a config override "isn't taking effect", when deciding HSQLDB vs MariaDB for a deployment, or when debugging why Flyway migration did or didn't run.
---

# Constretto config loading & embedded-vs-local DB selection

## Config load chain

`Configuration.java` builds one `ConstrettoConfiguration` in a **static final field**
(eagerly, on first class load — not lazily, not per-request):

```java
new ConstrettoBuilder()
    .createPropertiesStore()
    .addResource(Resource.create("classpath:application.properties"))
    .addResource(Resource.create("file:./application_override.properties"))
    .done()
    .getConfiguration();
```

`PropertiesHelper.findProperties()` (`PropertiesHelper.java:14-18`) just does
`Configuration.getMap()` into a `java.util.Properties`, and that's the single
`Properties` object threaded through `Main`, `EmbeddedDatabaseHelper`,
`DatabaseMigrationHelper` and `PropertiesHelper.findHttpPort()`. There is one
config snapshot for the process lifetime — nothing re-reads either file after
`Main`'s constructor runs.

## The override file is resolved against the process CWD, not the classpath or the jar

Verified by decompiling the actual dependency jar used here
(`org.constretto:constretto-core:2.2.3`, pinned in `pom.xml:30`):
`FileResource.exists()` and `.getInputStream()` both do `new File(path)` on the
literal string after stripping the `file:` prefix — i.e. `./application_override.properties`
resolves via plain `java.io.File`, which means **relative to `user.dir` (the
directory the JVM was launched from)**. It is *not* relative to the jar's
location, not relative to `src/main/resources`, and not on the classpath.

Consequence: `scripts/start-service.sh` and `scripts/update-service.sh` run
`java -jar <artifact>.jar` from whatever directory they're invoked in (typically
the service's home dir, e.g. `/home/<servicename>/`). If you `cd` somewhere else
before running the jar, or run it from an IDE with a different working directory,
the override file silently stops being picked up — see next point for exactly
how silent that failure is.

## A missing override file is not an error — it's silently skipped

Also verified by decompiling `PropertiesStore.addResourcesAsProperties`: for each
resource it checks `resource.exists()` **first**, and only calls `getInputStream()`
/ `Properties.load()` if that's true. If `./application_override.properties`
doesn't exist relative to CWD, Constretto does not throw, does not log a warning
from Constretto itself — it just moves on with whatever `classpath:application.properties`
already had. The only place you'd notice is `Main.logAllProperties()`
(`Main.java:74-91`), which logs every loaded key at `CRITICAL`/`debug` level —
that's the one reliable way to confirm your override actually landed, rather than
trusting that "the file exists somewhere in the repo."

Later-added resources win on key collisions: `ConstrettoUtils.mergePropertiesIntoMap`
is a plain `map.put(key, value)` per property, called in resource-add order, so
`file:./application_override.properties` keys overwrite the same keys from
`classpath:application.properties` — override really does override, but only for
the keys it actually sets.

## Naming trap: the shipped example override file has the wrong filename

`config_override/valuereporter_override.properties.example` is the template
README.md tells you to copy ("Create application_override.properties (use
application_override.properties.example)") — but the actual file in the repo is
named `valuereporter_override.properties.example`, not
`application_override.properties.example`. Copy it to **`application_override.properties`**
(the literal name `Configuration.java` hardcodes), in the CWD you'll launch the
jar from — copying it under its own name, or into `src/main/resources`, does
nothing.

## jdbc.useEmbedded / jdbc.setupNewDb drive EmbeddedDatabaseHelper and Flyway, not this repo's own code

`Main()`'s constructor (`Main.java:53-58`):

```java
new EmbeddedDatabaseHelper(resources).initializeDatabase();
if (useLocalDatabase(resources) && DatabaseMigrationHelper.isFlywaySupported(resources)) {
    new DatabaseMigrationHelper(resources).upgradeDatabase();
}
```

`EmbeddedDatabaseHelper(resources).initializeDatabase()` runs unconditionally —
it's the external `org.valuereporter.helper` class (not in this repo; jar not in
local `~/.m2`, so its internals weren't read) that must itself check
`jdbc.useEmbedded`/`jdbc.setupNewDb` and no-op when not embedded. From this
repo's side, those two keys are **not read anywhere in `net.whydah.statistics`**
except for logging (`Main.java:79-80`, `logCriticalProperty`) — all the actual
branching lives in the jar.

**Naming trap inside this repo**: `useLocalDatabase()` (`Main.java:265-269`)

```java
private boolean useLocalDatabase(Properties resources) {
    boolean useEmbedded = EmbeddedDatabaseHelper.useEmbeddedDb(resources);
    boolean useLocal = !useEmbedded;
    return useLocal;
}
```

"local" here means **not-embedded**, i.e. an external MariaDB/MySQL instance
that's assumed to already exist and already be reachable — the opposite of what
"local" usually implies next to "embedded" in this codebase's own README/property
comments. This boolean gates Flyway: `DatabaseMigrationHelper.upgradeDatabase()`
(schema migrations) only runs when you're **not** using the embedded HSQLDB. If
you flip to MariaDB and migrations don't appear to run, check `jdbc.useEmbedded`
actually reads `false` from the loaded config (via `logAllProperties`'s
`CRITICAL Property: jdbc.useEmbedded = ...` log line) before assuming Flyway
itself is broken.

## application.properties ships in a self-contradicting state — read which block is actually active

`src/main/resources/application.properties` has two overlapping blocks:

```
#jdbc.useEmbedded=false     # line 10 — commented out, dead
jdbc.setupNewDb=true        # line 11 — active

##############1. HSQLDB##########
jdbc.useEmbedded=true       # line 18 — active, wins because it's the only uncommented jdbc.useEmbedded
jdbc.driverClassName=org.hsqldb.jdbc.JDBCDriver
jdbc.url=jdbc:hsqldb:file:db/hsqldb/ValueReporter
```

Lines 22-28 contain two more commented-out blocks (plain MySQL, and
MySQL-via-MariaDB-driver) you swap in by commenting out the HSQLDB block and
uncommenting one of those — the file's own `##########Please comment out one of
these config############` banner (line 15) is the only place that says so. There
is no code-level validation that exactly one `jdbc.useEmbedded`/`jdbc.driverClassName`/`jdbc.url`
triple is active; if you uncomment a second block by mistake, Java `Properties`
semantics mean the last-defined key in the file simply wins silently (same
last-one-wins behavior as the Constretto override layering above, just within a
single file).
