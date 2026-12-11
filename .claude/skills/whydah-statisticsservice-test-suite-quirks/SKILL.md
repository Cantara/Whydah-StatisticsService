---
name: whydah-statisticsservice-test-suite-quirks
description: Explains why `mvn test` silently never runs `ApplicationStartupTest` even though it's a real, meaningful integration test, why all test classes compile against `org.junit.jupiter` on the classpath but actually run as JUnit4 via `junit-vintage-engine`, and why `DBDriverTest` passes without ever opening a database connection. Use this before adding a new test the "obvious" JUnit5 way, before debugging why a test you added or changed never seems to execute, before trusting `DBDriverTest` as DB-connectivity coverage, or when triaging a green `mvn test`/`mvn verify` that didn't catch an app-startup regression.
---

# Test suite quirks

## `ApplicationStartupTest` runs under neither `mvn test` nor `mvn verify`

`pom.xml`'s surefire config (~line 407-433) excludes it by name:

```xml
<!-- Exclude the problematic ApplicationStartupTest -->
<excludes>
    <exclude>**/ApplicationStartupTest.java</exclude>
</excludes>
```

That's a deliberate, documented exclusion — it's a real integration test (`src/test/java/net/whydah/statistics/integration/ApplicationStartupTest.java`) that boots the actual app via `new Main().start()` on a random port and hits `/reporter/health`, so it's slow/flaky enough to keep out of the unit-test run.

The trap: it does **not** get picked up by failsafe either. Maven-failsafe's default include patterns are `**/IT*.java`, `**/*IT.java`, `**/*ITCase.java` (the failsafe block at ~line 436-457 declares no `<includes>`/`<excludes>` of its own, and the parent POM — `no.cantara.emi:parent:8` — doesn't add any). `ApplicationStartupTest.java` matches none of those patterns, only `DependencyVersionCompatibilityIT.java` does. So despite the surefire comment framing this as "we run it elsewhere, just not in the fast suite," there is currently no `mvn` lifecycle phase that executes it — not `test`, not `verify`. It only runs if something invokes it directly (IDE, `mvn test -Dtest=ApplicationStartupTest` with the exclude overridden, etc.). If you're relying on it as a safety net for startup regressions, it isn't one right now.

## Near-duplicate test names split across surefire and failsafe

`src/test/java/net/whydah/statistics/integration/` has both:
- `DependencyCompatibilityTest.java` — plain `Test` suffix, runs under `mvn test` (surefire), checks Jersey/Spring/Jackson classes are on the classpath.
- `DependencyVersionCompatibilityIT.java` — `IT` suffix, runs under `mvn verify`/`mvn integration-test` (failsafe), checking almost the same set of classes (Jersey-Spring, Spring core, Jackson, plus DB/servlet/Jersey-media classes).

Easy to edit the wrong one, or to assume `mvn test` alone covers what's actually failsafe-only coverage (and vice versa).

## Every test class is JUnit4 via `junit-vintage-engine`, despite the Jupiter dependency

`pom.xml` declares `org.junit.jupiter:junit-jupiter` (test scope), but every test class in the repo (`ApplicationStartupTest`, `DependencyCompatibilityTest`, `DependencyVersionCompatibilityIT`, `JerseySpringIntegrationTest`, `SpringContextTest`, `DBDriverTest`) imports `org.junit.Test`/`org.junit.Before`/`org.junit.After` from plain JUnit4, not `org.junit.jupiter.api.*`. They run through `org.junit.vintage:junit-vintage-engine` (also declared, test scope), which bridges JUnit4-style tests onto the JUnit5 platform that surefire/failsafe 3.6.1 expect.

Practical effect: if you add a new test the "obvious" modern way — `import org.junit.jupiter.api.Test;`, `@BeforeEach` instead of `@Before` — it will still compile and still run (the Jupiter engine is on the classpath too), but it won't follow the same conventions as every other test in this file/package, and JUnit4-only features used elsewhere (e.g. `@Test(timeout = 30000)` in `ApplicationStartupTest`) have no JUnit5 equivalent via vintage — you'd need `@Timeout` from Jupiter instead, which is a different annotation entirely, not a drop-in rename.

## `DBDriverTest` doesn't test anything

`src/test/java/net/whydah/statistics/util/DBDriverTest.java` has two `@Test` methods, `testHSQLDB` and `testMariaDB`. Both follow this shape:

```java
try {
    Class.forName("org.hsqldb.jdbc.JDBCDriver");
} catch (Exception e) {
    System.err.println("ERROR: failed to load HSQLDB JDBC driver.");
    e.printStackTrace();
    assertTrue(e == null);   // only reached inside the catch block
}
//DriverManager.getConnection(hsqldbUrl, this.jdbcUserName, this.jdbcPassword);
//isExistingDb = true;
```

The only assertion (`assertTrue(e == null)`) sits inside the `catch` block, so it only runs when `Class.forName` has *already thrown* — at which point `e` is never null, so the assertion would always fail. If the driver loads successfully (the normal case, since both `mariadb-java-client` and the HSQLDB driver are on the classpath), the `try` block completes with zero assertions executed — the test "passes" having asserted nothing. The actual `DriverManager.getConnection(...)` call that would prove connectivity is commented out on both methods. Don't treat a green `DBDriverTest` as evidence the DB driver/URL/credentials actually work — it currently can't fail in any realistic scenario, and even if it could, it never attempts a real connection.
