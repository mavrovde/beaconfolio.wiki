# Roadmap

Live state: the [project board](https://github.com/users/mavrovde/projects/3) (Project 3). This page is the thematic view; the board is the source of truth for status.

## Where the product is going

Hirefolio started as one engineer's portfolio and is becoming an **open, forkable engineering‑portfolio + job‑search CRM**: a public site that recruiters find, an admin side that runs the search, and local‑AI features that cost nothing to operate.

## Release rails

| Rail | State | Content |
|---|---|---|
| **v1.11.1** | ✅ shipped | Guard hardening, pre‑push gate correctness, plugin curation |
| **v1.12.0** | ✅ shipped | The general‑portfolio pivot: site config layer, anonymized demo persona, recruiter inbox, integration/perf tier |
| **v1.13.0** | ✅ [shipped](Release-v1.13.0) | The CRM half: pipeline, interviews, notifications, translation, product‑named database |
| **v1.14.0** | 🚧 [in progress](Release-v1.14.0) | Reach: SEO/schema.org, deployment process, Vitest 5, de‑branding, marketing cover, tailored links, AI discoverability, analytics, voice |
| **fresh‑server deploy** | 🔓 owner‑gated | The cutover that makes "merge → live" real (#61, #112) |
| **v1.15 platform** | ⏳ queued | Template/product work: theming, i18n, feature flags, candidate‑model abstraction, autopilot, rebrand, toolkit packaging |
| **hygiene** | ⏳ continuous | Security and tooling debt paid down alongside features |

## The three arcs that define the product

1. **From personal site to product** — #66 anonymized the content, #288 renamed the database, #313 de‑brands the docs, #88 will settle the brand. Each step removes something a forker would otherwise inherit.
2. **From published to live** — the pipeline publishes images today; the rollout job exists and is health‑gated but stays inert until the `DEPLOY_*` secrets land. [[Production Deployment|Production-Deployment]] is the runbook for closing that gap on a shared multi‑project host.
3. **From portfolio to job‑search system** — the inbox, pipeline, interviews and notifications shipped in v1.13.0; discovery (SEO, AI‑agent readability, tailored application links) is v1.14's theme; autopilot is v1.15's.

## Working rules that shape the plan

- Every issue carries a milestone, a priority and at least one area label — no orphans.
- Every PR needs an independent review verdict before merge; hotfixes are expedited, never exempted.
- A release is finished when its retrospective is written and its lessons are enforced by gates, not when the tag is pushed.
