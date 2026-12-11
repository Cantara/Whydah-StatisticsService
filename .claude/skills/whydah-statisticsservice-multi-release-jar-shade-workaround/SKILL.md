---
name: whydah-statisticsservice-multi-release-jar-shade-workaround
description: Explains the maven-antrun-plugin "copy-java21-classes" step and the maven-shade-plugin Multi-Release settings in Whydah-StatisticsService's pom.xml, including a verified finding that the antrun copy is a no-op in a normal build. Use this when touching the build plugins section of pom.xml (antrun, shade, jar), when the packaged jar seems to be missing Java-21-specific behavior from a dependency (e.g. virtual-thread code paths), or when someone proposes deleting the antrun block as dead code.
---

# Whydah-StatisticsService: Multi-Release JAR vs. maven-shade-plugin

## The setup in `pom.xml`

Three plugins interact, in this order in the `<build><plugins>` block:

1. **`maven-antrun-plugin` execution `copy-java21-classes`** (bound to `prepare-package`,
   right before the shade plugin block):
   ```xml
   <copy todir="${project.build.outputDirectory}" overwrite="true" failonerror="false">
       <fileset dir="${project.build.outputDirectory}/META-INF/versions/21" includes="**/*"
                erroronmissingdir="false"/>
   </copy>
   ```
   Comment above it: "Add this plugin BEFORE the maven-shade-plugin". Added in commit
   `ea20f7c` ("removed constretto", Aug 2025) together with the shade changes below — not
   explained in a commit of its own.

2. **`maven-shade-plugin`** execution (phase `package`), with:
   - `createDependencyReducedPom=false`, commented "Add this to preserve Multi-Release JAR format"
   - a `<filters>` entry for `org.glassfish.jersey.*:*` forcing `<includes><include>**</include></includes>`,
     commented "CRITICAL: Ensure Jersey innate classes are included"
   - a `ManifestResourceTransformer` adding `<Multi-Release>true</Multi-Release>` to the merged manifest

3. **`maven-jar-plugin`** `default-jar` execution, which runs before shade and produces a plain
   jar that shade then overwrites in place (same final filename,
   `target/Whydah-StatisticsService-<version>.jar`).

## Verified: the antrun copy step is a no-op in a normal `mvn package`

Ran `mvn compile` and `mvn package` against this exact checkout and inspected the output:

- After `compile` (and still after the full `package`), `target/classes/` has **no `META-INF`
  directory at all** — only the project's own resources (`application.properties`,
  `applicationContext.xml`, `logback.xml`, …) and compiled `net/...` classes.
- So when `copy-java21-classes` runs at `prepare-package`, its source fileset
  (`target/classes/META-INF/versions/21`) does not exist. `erroronmissingdir="false"` swallows
  this silently — the `[echo]` line still prints ("Copying Java 21 classes to main classpath")
  but nothing is actually copied, and nothing anywhere else in this module's build (no
  `maven-dependency-plugin:unpack`, no custom resource copy — checked `pom.xml`, the parent POM
  `no.cantara.emi:parent:8`, `.github/workflows/sign-kcp.yml`, and `scripts/`) ever populates
  `target/classes/META-INF/versions/21` before that phase.
- The step would only do real work if some other plugin first unpacked a dependency's jar into
  `target/classes`, which nothing in this repo currently does.

**Do not assume this step is dead code and delete it without checking again** — it's cheap
insurance against a future build step reintroducing that unpack pattern, and it's harmless when
there's nothing to copy. But don't credit it for the Multi-Release behavior that actually works
today; that comes from (2), not (1).

## What actually preserves/activates the Java-21 classes

Inspected the final shaded jar's contents and manifest directly (`unzip -l`, `unzip -p
META-INF/MANIFEST.MF`):

- The jar genuinely contains `META-INF/versions/21/**` entries, merged in from dependencies
  that ship real Java-21 variants, at least:
  - `org/springframework/core/task/VirtualThreadDelegate.class` (spring-core)
  - `org/glassfish/jersey/innate/VirtualThreadSupport$Java21LoomishExecutors.class` (jersey-common)
  - `com/fasterxml/jackson/core/internal/shaded/fdp/v2_20_0/FastDoubleSwar.class` and
    `FastIntegerMath.class` (jackson-core)
- `maven-shade-plugin` merges these in automatically simply by unzipping every dependency jar
  and re-zipping all entries under their original paths — no special config is needed for the
  *files* to end up in the uber jar.
- The part that *is* load-bearing: the manifest transformer's `Multi-Release: true` entry.
  Without it, the JVM ignores `META-INF/versions/21/**` even though the class files are
  physically present in the jar — a shaded jar that merges MRJAR dependencies but forgets this
  manifest flag will silently run the base (pre-Java-21) class variants with no error. Confirmed
  present in the built manifest:
  ```
  Multi-Release: true
  ```
- The `org.glassfish.jersey.*:*` include-all filter is written as "CRITICAL" but its necessity
  wasn't independently re-verified here (would require removing it and re-diffing the jar); the
  global filter block it sits next to only excludes `META-INF/*.{SF,DSA,RSA}` signature files, so
  on its face it shouldn't be the thing stripping Jersey's versioned classes. Treat the comment's
  claim as plausible-but-unconfirmed if you're deciding whether to remove it.

## Practical implications

- If you ever see Java-21-specific behavior from a dependency (virtual threads, etc.) silently
  not kicking in from the **shaded** jar specifically (but working fine via `mvn exec:java` or in
  an IDE, where dependencies stay as separate jars on the classpath), check the shaded jar's
  manifest for `Multi-Release: true` first — that's the actual switch.
- If you add a new multi-release dependency and it needs its Java-21 variant preserved through
  shading, you don't need to touch the antrun block; confirm instead that nothing in the shade
  `<filters>` excludes its `META-INF/versions/21/**` path and that the manifest transformer still
  sets `Multi-Release: true`.
- This is distinct from the Flyway/Valuereporter version-pin issue documented elsewhere in this
  same `pom.xml` (`flyway.version` must match the Flyway bundled inside
  `org.valuereporter:valuereporter`'s jar-with-dependencies) — that's a version-compatibility
  problem during shading, not a multi-release-JAR structural one, even though both ultimately
  involve `maven-shade-plugin`.
