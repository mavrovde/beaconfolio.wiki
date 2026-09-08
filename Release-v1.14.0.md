# Release v1.14.0 — reach: discovery, deployment, tooling

**Status: IN PROGRESS** (not yet tagged) · target scope = the *v1.14 reach* rail · previous release: [[v1.13.0|Release-v1.13.0]]

Live state of every item is on the [project board](https://github.com/users/mavrovde/projects/3); this page is the narrative view, refreshed as items land.

## Landed on `main`

| Issue | PR | Delivered |
|---|---|---|
| **#309** | #314 | Vitest 5 migration — the deferred runner‑major trio resolved together. Uncovered that the "100 % coverage gate" was **convention only**: a suite at 84 % passed green. Real thresholds now enforce 100 % on all four metrics in all three projects. |
| **#310** (in‑repo half) | #315 | Panel‑free deployment process for a **shared, multi‑project** host: the [[Production Deployment|Production-Deployment]] runbook, the `ssh-deploy` agent skill, compose hardening (log bounds, memory ceilings, `container_name` removal, Postgres bound to loopback), `DEPLOY_DIR` → `/opt/hirefolio`. |
| **#71** | #317 | Recruiter‑discovery SEO: enriched `Person` JSON‑LD (schema.org validator: 0 errors / 0 warnings), canonical links that actually reach server‑rendered HTML, config‑generated `sitemap.xml`/`robots.txt`, and a real OG image — the site had been advertising a **404 image in every share**. |
| — | #312 | The v1.13.0 retrospective's config hardening (merge‑gate fixes, two new self‑tested lints), shipped as part of this cycle. |

## In review

- **#313 → PR #318** — de‑brand the docs to product voice (owner directive). 37 → 9 remaining domain references, all sanctioned; a new PII‑guard contract bans the maintainer domain on current‑guidance surfaces unless explicitly annotated.
- **#311** — marketing cover artwork: repo social preview + README hero banner, product‑branded, regenerable.

## Queued

**#250** tailored application links (`/for/:slug`) · **#252** AI‑agent discoverability (llms.txt, JSON Resume) · **#249** engagement analytics dashboard · **#264** voice channel with local Whisper transcription.

## Cycle telemetry so far

Three merged PRs behind independent review: **one approved on round 1 (33 %)**, mean **2.0 rounds** — both v1.14 prediction targets currently met, on a small sample.

What review caught this cycle, each a real defect rather than style: a coverage gate that measurably passed at 84 %; a memory ceiling that never bound the service it existed for; a canonical link invisible to every crawler; a de‑brand guard that let a straight revert through because the row contained the word "canonical"; and an SSR fetch with no timeout that hung `/sitemap.xml` for 45 s+ against a stalled backend (now 5 s with a graceful fallback).

## Security

**GO** — zero open alerts at the release SHA across all three sources. One new finding filed: **#316**, the merge gate lacks an `authorAssociation` trust filter (local tooling, not production‑reachable). CI flake gap filed as **#319**.

## Deployment status

Unchanged from v1.13.0: images publish, the live host is not rolled. The cutover is prepared but owner‑gated — see [[Production Deployment|Production-Deployment]].
