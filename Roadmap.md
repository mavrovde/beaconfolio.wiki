# Roadmap

Live state: the [project board](https://github.com/users/mavrovde/projects/3) (Project 3). This page is the thematic view; the board is the source of truth for status. **Every one of the 53 tracked items sits on a release rail** — there is no unbucketed backlog.

## Where the product is going

Hirefolio started as one engineer's portfolio and is becoming an **open, forkable engineering‑portfolio + job‑search CRM**: a public site that recruiters find, an admin side that runs the search, and local‑AI features that cost nothing to operate.

## Release rails

| Rail | State | Content |
|---|---|---|
| **v1.11.1** | ✅ shipped | Guard hardening, pre‑push gate correctness, plugin curation |
| **v1.12.0** | ✅ shipped | The general‑portfolio pivot: site config layer, anonymized demo persona, recruiter inbox, integration/perf tier |
| **v1.13.0** | ✅ [shipped](Release-v1.13.0) | The CRM half: pipeline, interviews, notifications, translation, product‑named database |
| **v1.14.0** | 🚧 [scope closed](Release-v1.14.0) | Reach: SEO/schema.org, deployment process, Vitest 5, de‑branding, marketing cover, tailored links, AI discoverability, analytics — **7 of 8 merged, one PR from the tag** |
| **v1.14.1** | ⏳ next | **Hardening**: the security, tooling and dependency debt this cycle surfaced — 10 items (was the "hygiene" rail; the empty backlog folded in) |
| **v1.14.2 cutover** | 🔓 owner‑gated | Makes "merge → live" real on the new host (#61, #112) — now a numbered patch release, not an open bucket |
| **v1.15 platform** | ⏳ queued | Template/product work: theming, i18n, feature flags, candidate‑model abstraction, autopilot, rebrand, toolkit packaging — **plus #264 voice/Whisper**, deferred from v1.14 |
| **v1.14.1 hardening** | ⏳ next | Replaces the old open-ended "hygiene" bucket: debt now has a release date instead of a holding pen |

## The three arcs that define the product

1. **From personal site to product** — #66 anonymized the content, #288 renamed the database, #313 de‑brands the docs, #88 will settle the brand. Each step removes something a forker would otherwise inherit.
2. **From published to live** — the pipeline publishes images today; the rollout job exists and is health‑gated but stays inert until the `DEPLOY_*` secrets land. [[Production Deployment|Production-Deployment]] is the runbook for closing that gap on a shared multi‑project host.
3. **From portfolio to job‑search system** — the inbox, pipeline, interviews and notifications shipped in v1.13.0; discovery (SEO, AI‑agent readability, tailored application links) is v1.14's theme; autopilot is v1.15's.

## The release sequence after v1.14.0

Three numbered releases replace what used to be open-ended buckets:

1. **v1.14.0** — the reach features (scope closed, one PR from the tag).
2. **v1.14.1 hardening** — ten items of security, tooling and dependency debt, most of it surfaced by this cycle's own reviews.
3. **v1.14.2 cutover** — the sequence that makes `merge → live` real: host + TLS per the [Production Deployment](Production-Deployment) runbook, then the three `DEPLOY_*` secrets, then the health-gated rollout takes over.

## Why debt gets a release, not a bucket

The old **hygiene** rail was open-ended: work landed there and stayed. It is now **v1.14.1 hardening** — a numbered patch release with ten items, so each one either ships or is explicitly reported as slipped. The empty **backlog** rail was folded into it for the same reason: #53 is genuinely upstream-blocked (no `lxml` wheel for python 3.14), and a rail records that at assembly time, whereas a backlog hides it.

## Working rules that shape the plan

- Every issue carries a milestone, a priority and at least one area label — no orphans.
- Every PR needs an independent review verdict before merge; hotfixes are expedited, never exempted.
- A release is finished when its retrospective is written and its lessons are enforced by gates, not when the tag is pushed.
