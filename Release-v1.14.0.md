# Release v1.14.0 — reach: discovery, deployment, tooling

**Status: IN PROGRESS** — 5 of 9 rail items done (not yet tagged) · target scope = the *v1.14 reach* rail · previous release: [[v1.13.0|Release-v1.13.0]]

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

## In progress

- **#252** — AI‑agent discoverability: llms.txt, JSON Resume endpoint, explicit AI‑crawler policy.

## Queued

**#250** tailored application links (`/for/:slug`) · **#249** engagement analytics dashboard · **#264** voice channel with local Whisper transcription.

## Cycle telemetry so far

Seven reviewed PRs behind independent review: **three approved on round 1 (43 %)**, mean **1.9 rounds** — both v1.14 prediction targets met, against a v1.13.0 baseline of 0 % and 3.13.

What review caught this cycle, each a real defect rather than style: a coverage gate that measurably passed at 84 %; a memory ceiling that never bound the service it existed for; a canonical link invisible to every crawler; a de‑brand guard that let a straight revert through because the row contained the word "canonical"; and an SSR fetch with no timeout that hung `/sitemap.xml` for 45 s+ against a stalled backend (now 5 s with a graceful fallback).

## Security

**GO** — zero open alerts at the release SHA across all three sources. One new finding filed: **#316**, the merge gate lacks an `authorAssociation` trust filter (local tooling, not production‑reachable). CI flake gap filed as **#319**.

## Deployment status

Unchanged from v1.13.0: images publish, the live host is not rolled. The cutover is prepared but owner‑gated — see [[Production Deployment|Production-Deployment]].
