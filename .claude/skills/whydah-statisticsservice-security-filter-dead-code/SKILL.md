---
name: whydah-statisticsservice-security-filter-dead-code
description: Explains that `SecurityFilter.doFilter` in Whydah-StatisticsService hardcodes `Integer statusCode = null; //FIXME` instead of calling its own `authenticateAndAuthorizeRequest(...)` method, so the STS application-token/user-token validation it implements never runs, and that the filter also has no `<filter>`/`<filter-mapping>` entry anywhere in `web.xml` or an annotation registering it with the servlet pipeline. Use this before relying on, fixing, testing, or reviewing security/auth behavior in this repo, before assuming any endpoint here is authenticated, or when triaging why unauthenticated requests reach `/observe/*`.
---

# SecurityFilter is a no-op, twice over

`src/main/java/net/whydah/statistics/security/SecurityFilter.java` looks like a real
auth filter — it's a `@Component`, it has STS client calls, path-pattern matching for
public endpoints, the works. It does not run any of that.

## The dead code (doFilter, line 48)

```java
@Override
public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) throws IOException, ServletException {
    HttpServletRequest servletRequest = (HttpServletRequest) request;

    Integer statusCode = null; //FIXME BLI original code: authenticateAndAuthorizeRequest(servletRequest.getPathInfo());
    if (statusCode == null) {
        chain.doFilter(request, response);
    } else {
        ((HttpServletResponse) response).setStatus(statusCode);
    }
}
```

`statusCode` is hardcoded `null` instead of calling the filter's own
`authenticateAndAuthorizeRequest(servletRequest.getPathInfo())` (defined right below it,
line 61). Since `statusCode` is always `null`, the `if` branch always takes
`chain.doFilter(...)` — every request is passed through. The real method, which:

- rejects `pathInfo == null` or `"/"` with `404`
- extracts `applicationTokenId` from the path and validates it via
  `CommandGetApplicationIdFromApplicationTokenId` / `CommandValidateApplicationTokenId`
- exempts STS's own calls and a fixed list of public path patterns
  (`applicationAuthPattern`, `userLogonPattern`, `userAuthPattern`,
  `pwPattern`, `userSignupPattern`, `listApplicationsPattern` — note `pwResetAuthPattern`
  is declared right alongside these but never added to the `patternsWithoutUserTokenId`
  array, so even inside this already-dead method it isn't actually exempted)
- otherwise extracts and validates `userTokenId` via `CommandValidateUserTokenId`

is fully implemented and compiles — it is simply never called from `doFilter`. It's
still invoked directly from unit tests (search for `authenticateAndAuthorizeRequest`
in `src/test`), so test coverage can look like the auth logic is "covered" when the
one call site that would make it matter in production is commented out by the FIXME.

## It's also never wired into the request pipeline at all

Even fixing the FIXME would not make this filter run, because nothing registers it as
a servlet filter:

- `src/main/resources/webapp/WEB-INF/web.xml` has a `<servlet>`/`<servlet-mapping>` for
  Jersey (`JerseyServlet`, mapped to `/observe/*`) and a Spring `ContextLoaderListener`
  — but **no `<filter>` or `<filter-mapping>` element at all**.
- `SecurityFilter` has no `@WebFilter` annotation (it's a plain `jakarta.servlet.Filter`
  decorated only with Spring's `@Component`), so Jetty's `AnnotationConfiguration`
  (enabled in `Main.java`'s `context.setConfigurationClasses(...)`) won't pick it up
  either — that scanner looks for `@WebServlet`/`@WebFilter`/`@WebListener`, not Spring
  annotations.
- `applicationContext.xml`'s `<context:component-scan base-package="net.whydah.statistics"/>`
  does instantiate `SecurityFilter` as a Spring bean (that's all
  `SpringContextTest.testSecurityFilterCanBeInitialized` actually checks — class
  loadability, not behavior), but a Spring bean implementing `Filter` is not
  automatically attached to the servlet chain without an explicit
  `DelegatingFilterProxy` or Boot's `FilterRegistrationBean`. Neither exists here.

So the class is reachable from Spring (it gets constructed, which is why the SDK's
`@Value`-driven STS URI/app-ID config has to resolve), but no incoming HTTP request to
`/observe/*` ever passes through its `doFilter`. There is no automated check anywhere
in this repo that would catch either of these gaps regressing or persisting — the only
existing test exercises class loading, not request behavior or filter registration.

## Why this matters when you touch this file

- Do not assume `/observe/*` has any application- or user-token enforcement today.
  Authorization (if any) is happening elsewhere, or not at all.
- "Fixing" the FIXME alone (restoring the `authenticateAndAuthorizeRequest(...)` call)
  is necessary but **not sufficient** — you also need a `<filter>`/`<filter-mapping>`
  in `web.xml` (or equivalent programmatic registration) targeting the Jersey
  servlet's path, or the method will still never run against a real request.
- If you add a regression test, assert on actual HTTP behavior through the filter
  chain (e.g. an unauthenticated request to a protected path getting `401`), not just
  that `SecurityFilter` or `authenticateAndAuthorizeRequest` can be instantiated/called
  directly — that's exactly the gap that let this ship unnoticed.
