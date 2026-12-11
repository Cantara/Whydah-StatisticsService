---
name: whydah-statisticsservice-jetty-bootstrap-and-health-handler
description: Explains the manual Jetty wiring in Main.start() (an explicit setConfigurationClasses() override on WebAppContext, plus a HandlerCollection of context/DefaultHandler/requestLogHandler/HealthHandler) and HealthHandler's internals-reaching GET /reporter/health implementation that writes straight to baseRequest.getResponse().getHttpOutput().getBuffer() instead of the normal servlet response path. Use this before touching Main.java's start() method, before bumping the jetty-* versions in pom.xml, before changing CONTEXT_PATH, or when the health endpoint starts returning empty/truncated bodies or 404s after a dependency bump.
---

# Jetty bootstrap and health handler (Main.start() / HealthHandler)

This service doesn't use Jetty's annotated/embedded-webapp conveniences — `Main.start()`
(`src/main/java/net/whydah/statistics/Main.java`, lines ~140-188) wires `WebAppContext` and
the handler chain by hand. `HealthHandler.java` then answers the health check by reaching past
the servlet API into Jetty's internal response buffer. Both are fragile in the same way: they
depend on exact Jetty 11 internals (`pom.xml` pins `jetty-servlet`/`jetty-webapp` to `11.0.26`)
and will not fail loudly if that assumption breaks — they'll compile, start, and misbehave.

## `Main.start()`: explicit `setConfigurationClasses()`

```java
context.setDefaultsDescriptor(null); // Don't use the default web.xml
context.setConfigurationClasses(new String[]{
        "org.eclipse.jetty.webapp.WebInfConfiguration",
        "org.eclipse.jetty.webapp.WebXmlConfiguration",
        "org.eclipse.jetty.webapp.MetaInfConfiguration",
        "org.eclipse.jetty.webapp.FragmentConfiguration",
        "org.eclipse.jetty.plus.webapp.EnvConfiguration",
        "org.eclipse.jetty.plus.webapp.PlusConfiguration",
        "org.eclipse.jetty.annotations.AnnotationConfiguration",
        "org.eclipse.jetty.webapp.JettyWebXmlConfiguration"
});
```

The comment above it ("Update the ClassList configuration to use the newer API") is a
breadcrumb from a past Jetty upgrade — this replaced an older `ClassList`-based API. The list
is a full replacement of Jetty's default configuration order, not an addition to it:

- `AnnotationConfiguration` is in the list deliberately — it's required for any `@WebServlet`/
  `@WebFilter`/CDI-style annotation scanning to work; if a future edit "simplifies" this list,
  check whether annotation-driven servlets/filters silently stop being picked up.
- `EnvConfiguration`/`PlusConfiguration` (from `jetty-plus`) are present for JNDI-style
  resource binding — removing them without checking `web.xml`
  (`src/main/resources/webapp/WEB-INF/web.xml`) for `<resource-ref>`/`<env-entry>` usage is a
  silent-breakage risk, not a compile error.
- `context.setAttribute("org.eclipse.jetty.server.webapp.ContainerIncludeJarPattern", ".*/[^/]*jstl.*\\.jar$")`
  exists so JSTL jars on the *container* classpath get scanned by `MetaInfConfiguration` even
  though they're not inside the webapp — this only matters if JSP/JSTL is ever added back; if
  it's dropped, nothing will look broken because nothing currently needs it.

If any of these fully-qualified class names move or get renamed in a Jetty major version bump,
`setConfigurationClasses()` fails at webapp-start time with a `ClassNotFoundException`-style
error, not a compile error — the jar still builds.

## The handler chain is a `HandlerCollection`, not a `HandlerList`

```java
HandlerCollection handlers = new HandlerCollection();
RequestLogHandler requestLogHandler = new RequestLogHandler();
handlers.setHandlers(new Handler[]{context, new DefaultHandler(), requestLogHandler, new HealthHandler()});
server.setHandler(handlers);
```

`HandlerCollection` (unlike `HandlerList`) calls **every** handler in the array for **every**
request, regardless of whether an earlier handler already set `baseRequest.setHandled(true)`.
Concretely this means:

- `HealthHandler.handle()` runs on *every single request* the server receives, not just
  `GET /reporter/health` ones. It's cheap (one `HttpMethod.GET.is(method) && target.equals(...)`
  check) so this isn't a performance bug today, but it means you can't reason about this list as
  "first match wins" — order here controls *sequencing* (e.g. request logging happening after
  the context had a chance to handle the request), not short-circuiting.
- If someone ever swaps `HandlerCollection` for `HandlerList` here (an easy-looking refactor —
  the two classes have near-identical constructors), the two `new Handler[]{...}` entries after
  whichever one sets `handled=true` would stop running. Don't make that swap without re-checking
  the request-logging and health-check behavior end-to-end.

## `HealthHandler`: bypasses the servlet response, writes straight to Jetty's buffer

`src/main/java/net/whydah/statistics/HealthHandler.java` extends `AbstractHandler` (Jetty's
low-level `Handler` SPI, not a `Servlet`) and, for `GET /reporter/health`, writes the response
like this instead of using `response.getWriter()`:

```java
ByteBuffer buffer = baseRequest.getResponse().getHttpOutput().getBuffer();
ByteBufferOutputStream out = new ByteBufferOutputStream(buffer);
PrintWriter writer = new PrintWriter(new OutputStreamWriter(out, charset));
...
writer.print(report.getReport());
writer.flush();
baseRequest.getHttpChannel().sendResponseAndComplete();
```

Things to know before touching this:

- `baseRequest.getResponse().getHttpOutput().getBuffer()` reaches into Jetty-internal classes
  (`org.eclipse.jetty.server.Request`/`HttpOutput`) rather than the `jakarta.servlet.http.
  HttpServletResponse` API every other handler in this codebase uses. These internal classes
  are exactly the ones most likely to be renamed/restructured across a Jetty major version (this
  pattern does not exist the same way from Jetty 12 onward, where the `Request`/`Response`/
  `Handler` APIs were redesigned) — a Jetty upgrade is the single most likely way this method
  silently stops compiling or starts producing empty/garbled bodies.
- The `getBuffer()` call returns a **fixed-size** buffer, which is why there's a
  `catch (BufferOverflowException e) { baseRequest.getResponse().resetContent(); }` around the
  whole thing. If `HealthReport.getReport()`'s JSON body ever grows past that buffer's capacity
  (e.g. someone adds a lot of `put(...)` entries via `HealthReport`, see
  `src/main/java/net/whydah/statistics/HealthReport.java`), the response is silently reset rather
  than erroring — the endpoint will return 200 with an empty/truncated body, not a 5xx. Don't
  diagnose a "health check looks empty" report by looking at `HealthReport` alone; check buffer
  size first.
- The target path is hardcoded as the literal string `"/reporter/health"` inside the handler —
  it is **not** derived from `Main.CONTEXT_PATH` (`"/reporter"`). If `CONTEXT_PATH` is ever
  changed, this comparison silently stops matching and the health endpoint 404s (falls through
  to `DefaultHandler`) with no compile-time signal.
- Every other path/method combination falls through the `if` with no `else` and no
  `setHandled(true)` — this is intentional ("little cheat for common request", per the existing
  comment) so `DefaultHandler`/the webapp context can still handle everything else, but it means
  this handler has no logging or fallback behavior of its own.

## Regression check that already exists

`src/test/java/net/whydah/statistics/integration/ApplicationStartupTest.java` boots the real
`Main` (random port via `jetty.http.port=0`, embedded DB) and asserts `GET /reporter/health`
returns 200 end-to-end. This is the one test that actually exercises the full chain described
above (`WebAppContext` configuration classes + `HandlerCollection` + `HealthHandler`'s buffer
write together) — run it after any change to `Main.start()`, `HealthHandler`, or the `jetty-*`/
`jakarta.servlet` versions in `pom.xml`. It does not cover the `BufferOverflowException` path or
non-`/reporter/health` requests, so a change that only affects those won't be caught by it.
