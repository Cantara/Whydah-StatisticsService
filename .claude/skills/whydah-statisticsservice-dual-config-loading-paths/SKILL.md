---
name: whydah-statisticsservice-dual-config-loading-paths
description: Explains that Whydah-StatisticsService has two independent, separately-initialized property resolvers — Spring's `<context:property-placeholder>` in `applicationContext.xml` (feeds `@Value`-annotated beans like `SecurityFilter`) and the static Constretto-backed `Configuration` class (feeds `Main`/`PropertiesHelper` and everything bootstrap-related) — each with its own timing, tag support and default-value syntax. Use this when adding a new config property, wiring a new `@Value` field, or debugging why a property that "is clearly in application.properties" isn't visible where you expected.
---

# Whydah-StatisticsService: two separate config resolvers, not one

## The two resolvers

**Resolver 1 — Spring property-placeholder** (`src/main/resources/applicationContext.xml`):

```xml
<context:property-placeholder location="classpath:application.properties,file:./application_override.properties"
                              ignore-resource-not-found="true"/>
```

This feeds `${...}` placeholders into Spring beans — today that's exactly two values,
both consumed by `security/SecurityFilter.java`'s `@Autowired` constructor:

```java
public SecurityFilter(@Value("${securitytokenservice:http://localhost:9998/tokenservice}") String stsUri,
                      @Value("${securitytokenservice.appid:2211}") String stsAppId)
```

(the two manually-declared `String` beans `securityTokenService` /
`securityTokenServiceAppId` further up in the same XML are vestigial — nothing
`@Autowired`-wires them by name, `SecurityFilter`'s constructor params are resolved
directly from the placeholder, not from those beans).

Spring's placeholder only exists once the webapp's `ContextLoaderListener` starts — see
`web.xml`'s `contextConfigLocation` → `classpath:applicationContext.xml`. That happens
when Jetty starts the `WebAppContext` in `Main.start()`.

**Resolver 2 — Constretto `Configuration`** (`src/main/java/net/whydah/statistics/Configuration.java`):

```java
private static final ConstrettoConfiguration configuration = new ConstrettoBuilder()
        .createPropertiesStore()
        .addResource(Resource.create("classpath:application.properties"))
        .addResource(Resource.create("file:./application_override.properties"))
        .done()
        .getConfiguration();
```

This is a `static final` field — it initializes the moment the `Configuration` class is
first touched by the JVM classloader, which is as soon as `PropertiesHelper.findProperties()`
calls `Configuration.getMap()`. That call happens inside the `Main()` constructor
(`Main.java` line 48), **before** `server = new Server(jettyPort)` is even created, i.e.
well before Jetty or Spring exist. Everything downstream of it — `EmbeddedDatabaseHelper`,
`DatabaseMigrationHelper`/Flyway, `PropertiesHelper.findHttpPort()` — runs off this
Constretto-backed `Properties` object, never through Spring.

## Why "same two files" doesn't mean "same behavior"

Both resolvers point at the literal same two locations —
`classpath:application.properties` and `file:./application_override.properties` — so a
key that's present in those files is *readable* by both. That similarity is what makes
this trap easy to miss: the resolvers are not reading different files, they're reading
the same files through two engines with different semantics:

- **Tags.** `application.properties` already contains a tag-scoped key:
  `@dev.sslverification=disabled` (activated via `-DCONSTRETTO_TAGS=dev`, per the comment
  above it). Constretto understands `@tag.key` overrides; Spring's property-placeholder
  does not — it would treat `@dev.sslverification` as a literal, unrelated key name. A
  property that's only ever defined in tagged form for Constretto consumers will not
  resolve to anything sensible if you later reference the bare key name (`sslverification`)
  from a Spring `@Value`.
- **Default-value syntax.** Spring's defaults are inline in the placeholder string itself
  (`${key:default}`, as both `@Value` annotations above do). Constretto's defaults are a
  Java-side overload (`Configuration.getInt(key, defaultValue)`); there's no `:default`
  syntax inside the property file for it. Porting a default from one style to the other
  silently drops it if you just copy the string.
- **Timing.** Resolver 2 is fully resolved and already driving DB setup before Resolver 1
  (Spring) even exists. A property meant to influence startup logic in `Main`/
  `PropertiesHelper` must go through `Configuration`, full stop — adding it only to
  `applicationContext.xml` (e.g. as a new manually-declared bean, like the two vestigial
  `String` beans) has no effect on anything in `Main.java`, because Spring hasn't started
  yet when that code runs.

## The practical rule

- New config consumed by **`Main.java`, `PropertiesHelper.java`, or anything the
  constructor-time bootstrap touches** → must be readable via `Configuration.getMap()` /
  `Configuration.getString()`/etc. Adding it to `applicationContext.xml` alone does
  nothing for these consumers.
- New config consumed by a **new `@Value`-annotated field on a Spring-managed bean**
  (there is currently exactly one: `SecurityFilter`) → must be resolvable by the Spring
  placeholder. Since both resolvers read the same two files, putting the plain key in
  either `application.properties` or `application_override.properties` satisfies both —
  but a **tag-scoped** key (`@dev.foo=...`) only resolves for Constretto consumers, not
  for `@Value`.
- If you add a brand-new `@Component`/`@Value` class, remember it must land under
  `net.whydah.statistics` or `org.valuereporter` to be picked up by
  `<context:component-scan>` in `applicationContext.xml` — being on the classpath isn't
  enough for Spring to see it, and being visible to Spring doesn't make it visible to
  `Configuration`'s static map or vice versa. They are two independent object graphs that
  happen to agree on where the property files live.
