---
name: whydah-statisticsservice-ec2-deploy-scripts
description: Explains the legacy Cantara EC2 deploy flow in scripts/{create-service,start-service,update-service}.sh — including a literal terminal-pasted duplicate (with a stray shell-prompt line) baked into the committed create-service.sh — and how update-service.sh resolves "latest SNAPSHOT" and prunes old jars. Use this before running, editing, or copying any of these scripts, before trusting create-service.sh to behave like a normal idempotent provisioning script, or when triaging a deploy that failed partway through user/service setup on an EC2 box.
---

# Whydah-StatisticsService EC2 deploy scripts

Three scripts in `scripts/` implement the legacy (pre-container) Cantara deploy flow for this
service onto a plain EC2 box. They are standalone shell, not called from Maven/CI — someone
(or `create-service.sh` itself) runs them by hand on the target host.

## `create-service.sh` — contains a baked-in duplicate of itself

This is the concrete bug the skill exists to flag. As committed, the file is:

- Lines 1–23: shebang, usage check, and the `servicename`/`groupid` parsing + `useradd` block.
- **Line 24: `[ec2-user@ip-10-30-1-158 ~]$ more create-service.sh`** — a literal shell-prompt
  line, clearly left over from someone pasting terminal output (from running `more` on the file
  on an EC2 box) back into the script instead of its intended content.
- Lines 25–47: the *same* shebang-through-`useradd` block repeated verbatim.
- Lines 48–93: the rest of the real script (su-wrapper, `start-service.sh`/`update-service.sh`
  templating, chown, "next steps" banner) — this part exists only once, after the duplicate.

Effect if you run it as-is (bash, no `set -e`):
- Line 24 is parsed as a command named `[ec2-user@ip-10-30-1-158` (no space after `[`, so it's
  not the `test` builtin) — bash prints `command not found` and continues, it does not abort the
  script.
- The user-creation logic (lines 1–23) then effectively runs twice back-to-back. This happens to
  be harmless today only because it's guarded by `if id "$username" >/dev/null 2>&1`, so the
  second pass is a no-op.
- Everything from line 48 onward (the part that actually matters — creating
  `su_to_<user>.sh`, `/home/<user>/start-service.sh`, and templating
  `/home/<user>/update-service.sh` from `update-service-template.sh` in Cantara's `devops` repo)
  only runs once, at the end, as intended.

So the script is NOT currently broken for a normal `./create-service.sh <name> <group.id>`
invocation on a Linux box — the duplication is inert today. The risk is latent: anyone who adds
`set -e`/`set -euo pipefail` (a very normal "harden this old script" move), or who manually
copies just the first ~40 lines somewhere, or who re-pastes this block into another script, will
hit the stray prompt line as a hard failure. Treat the duplicate block as a liability to clean up,
not a cosmetic one to ignore — when touching this file, delete lines 24–47 (the stray prompt plus
the second copy) rather than building around them.

Also note while editing this file: it hardcodes `TODO-set-groupid` as the fallback when no
group-id argument is given (line 11, inside the `if [ -z "$2" ]` branch, next to a dead
`//empty` line that isn't valid shell and is just a visual placeholder/comment-typo — it's inside
an `if` block that already has a real command, so it doesn't execute, but don't mistake it for an
active no-op marker). If you call this script with only one argument, every file it templates
downstream will contain the literal string `TODO-set-groupid`.

## `update-service.sh` — "latest SNAPSHOT" means "scrape Nexus HTML/XML by regex"

Resolves the newest SNAPSHOT jar by GET-ing Maven metadata from
`mvnrepo.cantara.no` (Cantara's Nexus) and grepping it — there's no real Maven resolver here:

```bash
path="$snapshotRepo/$groupId/$artifactId"     # groupId=net/whydah/service, artifactId=Whydah-StatisticsService
version=`curl -s "$path/maven-metadata.xml" | grep "<version>" | grep "$V" | sed ... | tail -n 1`
build=`curl -s "$path/$version/maven-metadata.xml" | grep '<value>' | head -1 | sed ...`
JARFILE="$artifactId-$build.jar"
```

- `V=SNAPSHOT` is hardcoded at the top of the file — this script only ever tracks the latest
  snapshot, never a pinned release, unless you edit `V` to a real version string (which flips it
  into the `else` branch and builds the release URL/filename directly instead).
- The version match is `grep "$V"` over every `<version>` line, then `tail -n 1` (last match) —
  if `mvnrepo.cantara.no`'s metadata ever lists versions out of the order this script assumes,
  this silently picks the wrong one with no error.
- After download it does `ln -s $JARFILE $artifactId.jar` (unlinking any existing symlink first)
  — `start-service.sh`'s `$Version`/`jar` consumers are expected to run against this stable
  `Whydah-StatisticsService.jar` symlink name, not the timestamped filename.

### Jar pruning

```bash
nrOfJarFilesToDelete=`ls $jar -A1t | tail -n +6 | wc -l`
...
ls $jar -A1t | tail -n +6 | xargs rm
```

`$jar` is the glob `Whydah-StatisticsService*.jar`, which also matches the symlink itself. `ls
-t` sorts newest-first, so `tail -n +6` skips the 5 newest matches (4 real jars + the symlink)
and deletes everything older — i.e. it keeps the 4 newest downloaded jars plus the symlink,
per the script's own comment. If you ever rename the symlink or the artifact, double check this
glob still only matches what you expect before trusting the `rm`.

## `start-service.sh`

Used by `Whydah/dev-quickstart` (per its own comment), not directly by the two scripts above. It
expects `$Version` and `$env_vars` as pre-set environment variables from the caller:

- `$Version = "FROM_SOURCE"` → it searches `target/*` for a built, non-javadoc, non-`original`,
  non-`lib` SNAPSHOT jar and uses that.
- Any other value for `$Version` → it ignores that value entirely and hardcodes
  `Whydah-StatisticsService.jar` (the symlink `update-service.sh` maintains) — so setting
  `Version` to e.g. a specific build string does nothing here; only the literal string
  `FROM_SOURCE` changes behavior.

## Why this matters together

`create-service.sh` provisions the box and writes out `update-service.sh` (templated from
Cantara's shared `devops` repo, not this repo's own `update-service.sh` — don't confuse the two:
the one this repo ships is a local copy/reference, the one actually installed on the box comes
from `https://raw.githubusercontent.com/Cantara/devops/master/scripted_deploy/update-service-template.sh`)
and `start-service.sh` into the new user's home directory, then tells the operator to run
`update-service.sh` followed by `start-service.sh`. The duplicate-block bug in `create-service.sh`
is the one piece of this flow that's a defect in committed code rather than inherent to the
scripted-deploy design — everything else here (Nexus-metadata scraping, keep-4-jars pruning,
env-var-driven source/jar resolution) is intentional, just undocumented, which is why this skill
spells it out.
