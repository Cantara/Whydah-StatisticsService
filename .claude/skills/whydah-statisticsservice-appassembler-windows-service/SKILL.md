---
name: whydah-statisticsservice-appassembler-windows-service
description: Explains the appassembler-maven-plugin + maven-assembly-plugin packaging path in Whydah-StatisticsService's pom.xml, which generates a Windows-only JSW service wrapper and a zip distribution that the project's actual EC2 deploy scripts never use. Use this skill when touching the `generate-jsw-scripts` execution, `src/main/assembly/assembly.xml`, anything under `config_override/`, or when asked why a Windows-service artifact exists next to Linux-only `scripts/*.sh`.
---

# AppAssembler Windows-service packaging (unused by the real deploy path)

## What actually ships to production

`scripts/update-service.sh` downloads the **shaded jar** directly from
`mvnrepo.cantara.no` (`net/whydah/service/Whydah-StatisticsService/.../Whydah-StatisticsService-<version>.jar`)
and `scripts/create-service.sh` runs it on an EC2 Linux box with a plain
`nohup java -jar /home/<user>/<servicename>.jar &` (see the generated
`start-service.sh` template). That's the whole production deploy: no
Windows, no service manager, no appassembler zip anywhere in the chain.

## What the appassembler plugin builds instead

`pom.xml` (~line 580) has a second, parallel packaging path that nothing in
`scripts/` consumes:

```xml
<groupId>org.codehaus.mojo</groupId>
<artifactId>appassembler-maven-plugin</artifactId>
<version>2.1.0</version>
```

Its `generate-daemons` execution (`generate-jsw-scripts`, bound to `package`)
configures exactly **one** daemon (`${project.name}`, main class
`net.whydah.statistics.Main`) with exactly **one** JSW platform:

```xml
<includes>
    <include>windows-x86-64</include>
</includes>
```

There is no `linux-x86-64`/`linux-x86-32`/`macosx-x86-64` entry — this is
Windows-service-only, in a repo whose only real deploy target is Linux.
The generator config sets `wrapper.ntservice.name` /
`wrapper.ntservice.displayname` to `${service.name}`
(`Whydah-StatisticsService`), i.e. it's wiring up a literal Windows NT
service, not just a startup script.

**`config_override` means two unrelated things in this repo** — don't
conflate them:

1. **Appassembler's `configuration.directory.in.classpath.first` =
   `config_override`** (pom.xml ~line 603‑605): tells the generated JSW
   wrapper to put a `config_override/` directory *first* on the runtime
   classpath, ahead of whatever's packaged in the jar.
2. **The repo-root `config_override/valuereporter_override.properties.example`**
   is an unrelated, hand-maintained example file for overriding
   Valuereporter DB settings — it has nothing to do with the appassembler
   classpath mechanism above and isn't consumed by it.

## `assembly.xml`'s zip layout — and the dead file inside it

`src/main/assembly/assembly.xml` builds the distribution zip from four
`fileSet`s:

| Source | → Output in zip | Notes |
|---|---|---|
| `${project.build.directory}/jsw/${project.name}` | `/` (root) | the JSW-generated Windows service tree (bin/conf/lib/wrapper) |
| `src/main/assembly/config_override/` (`logback.xml` only) | `config_override/` | the classpath-first override dir appassembler points at |
| `src/main/resources/*.properties` | `config_examples/` | ships `application.properties` as a *reference example*, not live config |
| `src/main/assembly/config_override/` (`logback.xml` only) | `config_examples/` | same logback.xml, duplicated as an example copy |

**Gotcha:** `src/main/assembly/config_override/application.properties`
exists on disk next to `logback.xml`, but the `includes` on that fileSet
only lists `logback.xml` — `application.properties` in that directory is
never picked up by any fileSet and never ends up in the zip. If you add a
new override file here expecting it to ship, check the `<includes>` list;
it isn't "everything in this folder."

## When this matters

- If someone asks to add a new config file to the Windows distribution,
  it needs an explicit `<include>` in the matching `assembly.xml` fileSet
  — adding the file to `src/main/assembly/config_override/` alone does
  nothing.
- If someone asks to make this deployable on Linux via appassembler, note
  that today's `generatorConfiguration` has no non-Windows platform at
  all; that's a config addition, not a bug fix.
- Don't assume the appassembler zip is what's running in any environment
  you're debugging — check `scripts/update-service.sh` / the running
  process first; production is the shaded jar, not this zip.
