# Release v1.14.0 — reach: discovery, deployment, tooling

**Status: SCOPE CLOSED** — 7 of 8 rail items merged, one PR (#325) from the tag · target scope = the *v1.14 reach* rail · previous release: [[v1.13.0|Release-v1.13.0]]

Live state of every item is on the [project board](https://github.com/users/mavrovde/projects/3); this page is the narrative view, refreshed as items land.

## Landed on `main`

| Issue | PR | Delivered |
|---|---|---|
| **#309** | #314 | Vitest 5 migration — the deferred runner‑major trio resolved together. Uncovered that the "100 % coverage gate" was **convention only**: a suite at 84 % passed green. Real thresholds now enforce 100 % on all four metrics in all three projects. |
| **#310** (in‑repo half) | #315 | Panel‑free deployment process for a **shared, multi‑project** host: the [[Production Deployment|Production-Deployment]] runbook, the `ssh-deploy` agent skill, compose hardening (log bounds, memory ceilings, `container_name` removal, Postgres bound to loopback), `DEPLOY_DIR` → `/opt/hirefolio`. |
| **#71** | #317 | Recruiter‑discovery SEO: enriched `Person` JSON‑LD (schema.org validator: 0 errors / 0 warnings), canonical links that actually reach server‑rendered HTML, config‑generated `sitemap.xml`/`robots.txt`, and a real OG image — the site had been advertising a **404 image in every share**. |
| — | #312 | The v1.13.0 retrospective's config hardening (merge‑gate fixes, two new self‑tested lints), shipped as part of this cycle. |

| **#313** | #318 | De‑branding to product voice (owner directive). 37 → 9 remaining domain references, all sanctioned. Its guard was proven bypassable **twice** — first a bare "canonical" anywhere on a line exempted it, then a hand‑maintained include list failed **open** for five real files — before the scope model was inverted: everything tracked minus named exclusions. The reviewer branded 13 files, three at paths invented on the spot; all 13 caught. |
| **#311** | #320 | Product‑branded cover artwork: social preview, README banner, site `og:image`, and a **deterministic** renderer with a rebrand path, a PNG chunk allowlist, a SHA‑pinned font and a 16‑case self‑test. See [[Repository Images|Repository-Images]] for setup. |

| **#252** | #322 | AI‑agent discoverability: `llms.txt`, a JSON Resume endpoint and an explicit crawler policy. Review caught a CodeQL‑HIGH markdown‑escape hole reachable from post titles, and a security test that passed with the PII control **deleted**. |
| **#250** | #323 | Tailored application links `/for/:slug` with a CV variant, `noindex`, and visit counting. Review caught an **expiry off‑by‑one that silently minted already‑dead links** — and it was *test‑locked*, so the suite defended it — plus an unauthenticated unlimited write on a public path. |

## In review

- **#249 → PR #325** — engagement analytics dashboard. Round 1 caught an **Alembic head fork**: #325 and #323 chained onto the same parent, so the second to merge would fork the graph, and since the container runs `alembic upgrade head` at every start the production backend would not boot. #323 merged first; #325 re‑chains onto it.

## Deferred

- **#264** voice channel with local Whisper transcription → **v1.15**, by owner decision (2026‑09‑09). Nothing blocked or reduced in scope; it ships as a v1.15 headline rather than a late v1.14 addition.

## After this release

**[v1.14.1 hardening](Execution-Board)** — ten items of security, tooling and dependency debt, most of it surfaced by this cycle's own reviews.

## Cycle telemetry so far

Nine PRs merged behind independent review: **three approved on round 1 (33 %)**, mean **2.0 rounds** — both v1.14 prediction targets met, against a v1.13.0 baseline of 0 % and 3.13.

What review caught this cycle, each a real defect rather than style: a coverage gate that measurably passed at 84 %; a memory ceiling that never bound the service it existed for; a canonical link invisible to every crawler; a de‑brand guard that let a straight revert through because the row contained the word "canonical"; and an SSR fetch with no timeout that hung `/sitemap.xml` for 45 s+ against a stalled backend (now 5 s with a graceful fallback).

## Security

**GO** — zero open alerts at the release SHA across all three sources. One new finding filed: **#316**, the merge gate lacks an `authorAssociation` trust filter (local tooling, not production‑reachable). CI flake gap filed as **#319**.

## Deployment status

Unchanged from v1.13.0: images publish, the live host is not rolled. The cutover is prepared but owner‑gated — see [[Production Deployment|Production-Deployment]].
