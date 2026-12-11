---
name: whydah-statisticsservice-kcp-signing-workflow
description: Explains how Whydah-StatisticsService's knowledge.yaml gets re-signed via Cantara's shared sign-kcp.yml reusable workflow (push-to-knowledge.yaml trigger only), and documents the live drift between knowledge.yaml, pom.xml and llms.txt. Use this skill before editing knowledge.yaml, bumping pom.xml's version, touching llms.txt, or debugging why knowledge.yaml.sig didn't update after a release.
---

# Whydah-StatisticsService KCP signing workflow

## The trigger is narrower than "the manifest changed"

`.github/workflows/sign-kcp.yml`:

```yaml
on:
  push:
    branches: [main, master]
    paths: [knowledge.yaml]
  workflow_dispatch:

jobs:
  sign:
    uses: Cantara/.github/.github/workflows/sign-kcp.yml@main
    secrets: inherit
```

This repo's copy of the workflow is just the caller. The actual signing logic
(what key is used, how `knowledge.yaml.sig` is produced and committed back)
lives in `Cantara/.github/.github/workflows/sign-kcp.yml@main`, a different
repo — it was not read for this skill, so don't assume its internals from
here.

What matters locally: the `paths: [knowledge.yaml]` filter means **only a
push that touches `knowledge.yaml` itself, on `main` or `master`, re-runs the
signer.** A `workflow_dispatch` escape hatch exists for a manual re-sign
without a qualifying commit (e.g. `gh workflow run sign-kcp.yml`). Nothing
else — not a `pom.xml` version bump, not a `README.md` or `llms.txt` edit —
will re-trigger it, even though `knowledge.yaml` itself embeds a `version:`
field that duplicates `pom.xml`'s version.

## Live proof this gap bites: the repo is currently stale

As of this writing, three independent pieces of KCP metadata disagree with
each other and with the actual code:

| Field | Says | Reality | Source |
|---|---|---|---|
| `knowledge.yaml` → `version:` | `2.31.8-SNAPSHOT` | `pom.xml` → `<version>2.31.37-SNAPSHOT</version>` | compare the two files |
| `knowledge.yaml` → `units[0].path` (`stats-collector`) | `src/main/java/net/whydah/service` | real package is `src/main/java/net/whydah/statistics` (with a `statistics/security` subpackage) | `find src/main/java/net/whydah` |
| `llms.txt` | "KCP v0.14 manifest for this repository (wiki-hosted): `https://wiki.cantara.no/knowledge/repos/Whydah-StatisticsService.yaml`", signing key delegated to `https://wiki.cantara.no/.well-known/kcp-signing-key.pub` | `knowledge.yaml` itself says `kcp_version: "0.26"`, is self-hosted in this repo, and carries its own embedded `signing.public_key` + a `signing.signature` URL pointing at this repo's own `knowledge.yaml.sig` on `master` | `llms.txt` vs `knowledge.yaml` header |

The `llms.txt` contradiction is the sharper problem: an agent that follows
`llms.txt`'s "Structured Navigation" section fetches a *different*,
older-protocol-version manifest from the wiki instead of the real,
CI-signed, repo-local one — and would need to trust a different signing key
to do it. `llms.txt` was never updated when the repo moved to self-hosted
KCP v0.26 (see commit history below); it still describes the pre-migration
state.

Git history confirms the timeline — `knowledge.yaml.sig` was last touched by
`8f6d178` ("chore(kcp): update knowledge.yaml.sig [skip-sign]") on
2026-07-14, while `pom.xml` was bumped to `2.31.37-SNAPSHOT` on 2026-11-30 —
over four months later, with no corresponding `knowledge.yaml` commit, so
the signer never ran:

```
8f6d178 chore(kcp): update knowledge.yaml.sig [skip-sign]
614317c chore(ci): add org sign-kcp caller workflow
71ce1cf chore: KCP 0.26 — repair manifest YAML, add serving endpoint binding
61d3b4f chore: refresh KCP manifest signatures [skip-sign]
6663267 chore: upgrade knowledge.yaml to KCP v0.21 gold standard [skip-sign]
152d5c7 feat(kcp): add llms.txt for agent discoverability
f377b1a docs: add knowledge.yaml — KCP manifest for Synthesis indexing
```

Several of the commits that themselves edit `knowledge.yaml`/
`knowledge.yaml.sig` carry a `[skip-sign]` tag in the message. This looks
like a loop-guard convention (so the signer's own commit, or a hand-authored
one, doesn't re-trigger itself) but that mechanism lives in the reusable
workflow, not here — treat it as an inferred pattern to check against the
actual `Cantara/.github` workflow before relying on it, not a confirmed rule.

## What `knowledge.yaml`'s signing block actually says

```yaml
kcp_version: "0.26"
signing:
  scheme: ed25519
  scope: this-manifest
  public_key: "MCowBQYDK2VwAyEAuipgusnqU9vjf3p2yPVLD/DmERT6tBbLOqEETdxAhMU="
  signature: "https://raw.githubusercontent.com/Cantara/Whydah-StatisticsService/master/knowledge.yaml.sig"
serving:
  manifest:
    - https://raw.githubusercontent.com/Cantara/Whydah-StatisticsService/master/knowledge.yaml
  mcp:
    - https://mcp.cantara.no/mcp
```

`knowledge.yaml.sig` is an 88-byte detached signature file (no YAML/JSON
wrapper, just the signature payload) sitting next to `knowledge.yaml` at the
repo root. There is no `content_hash` field in this manifest (unlike some
other KCP-adopting repos) — the signature's scope is `this-manifest`, i.e.
over the manifest file's own bytes, so any edit to `knowledge.yaml` —
including just fixing the `version:` or `units[0].path` drift above —
invalidates `knowledge.yaml.sig` and requires the signer to re-run.

## If you're the one fixing this

1. Edit `knowledge.yaml`: bump `version:` to match `pom.xml`, fix
   `units[0].path` to `src/main/java/net/whydah/statistics`.
2. Fix `llms.txt` to point at this repo's own self-hosted, signed manifest
   (`knowledge.yaml` via the `serving.manifest` URL above) instead of the
   stale wiki v0.14 copy, and drop or update the delegated signing-key line
   to match the key actually embedded in `knowledge.yaml`.
3. Push the `knowledge.yaml` change to `main`/`master` (or run
   `workflow_dispatch` manually) so `sign-kcp.yml` fires and
   `knowledge.yaml.sig` gets regenerated — editing `knowledge.yaml` without
   that push leaves a manifest whose signature no longer verifies.
4. `llms.txt` and `pom.xml` changes alone will **not** trigger re-signing —
   only `knowledge.yaml` is in the path filter — so don't assume a version
   bump or doc fix is covered by CI here.

## Why this is a separate concern from the other Whydah-StatisticsService skills

`whydah-support-services`, `cantara-whydah` and `whydah-sts-development`
cover the application/platform side (SDK usage, STS integration, support
ops). This skill is specifically about the repo's own CI-driven KCP
manifest-signing mechanics and the self-inflicted metadata drift between
`knowledge.yaml`, `pom.xml` and `llms.txt` — it doesn't touch application
code at all.
