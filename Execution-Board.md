# Execution board

Snapshot of [Project 3](https://github.com/users/mavrovde/projects/3), 2026‑09‑09 — **v1.14.0 shipped**. **27 of 53 items done — every item now sits on a release rail; nothing is unbucketed.** Every item carries its own `Tokens (k)` / `Time (min)` statistics, updated the moment it lands.

## By rail

| Rail | Done | Total | State |
|---|---:|---:|---|
| v1.11.1 | 5 | 5 | ✅ shipped |
| v1.12.0 | 5 | 5 | ✅ shipped |
| v1.13 CRM | 10 | 10 | ✅ shipped — #265 (cross-release tracker) and #70 (remaining work) were moved off this rail, which had made a shipped release read as incomplete |
| **v1.14.0 reach** | 8 | 8 | ✅ **SHIPPED 2026‑09‑09** — tag `v1.14.0`, 22/22 pipeline green; #264 deferred to v1.15 |
| **v1.14.2 cutover** | 1 | 3 | 🔓 owner‑gated (#61, #112) — the patch release that makes merge→live real |
| v1.15 platform | 0 | 12 | ⏳ queued — #70 public self-service booking, #264 voice/Whisper, #265 roadmap tracker |
| **v1.14.1 hardening** | 0 | 10 | ⏳ **next release** — was "hygiene"; absorbed the backlog |

## v1.14 detail

| Issue | Status | Notes |
|---|---|---|
| #71 SEO & schema.org | ✅ Done | Validator‑clean structured data; fixed a canonical link that never reached SSR output |
| #309 Vitest 5 | ✅ Done | Coverage gate made real (was passing at 84 %) |
| #310 Deploy process | 🚧 In progress | In‑repo half merged; wiki page, rehearsal and cutover are owner‑gated |
| #313 De‑branding | ✅ Done | PR #318 — guard rewritten twice until it fails closed; 13 branded files caught in the reviewer's positive control |
| #311 Marketing cover | ✅ Done | PR #320 — deterministic renderer, PNG chunk allowlist, 16-case self-test |
| #252 AI discoverability | ✅ Done | PR #322 — llms.txt, JSON Resume, crawler policy; a CodeQL-HIGH escape hole and a security test that passed with the control deleted were caught in review |
| #250 Tailored links | ✅ Done | PR #323 — `/for/:slug`; review caught an expiry off-by-one that silently minted dead links (test-locked) and an unauthenticated unlimited write |
| #249 Engagement analytics | ✅ Done | PR #325 — review caught an Alembic head fork that would have stopped the production container booting, and pool starvation under load (#326) |
| #264 Voice channel | ➡️ v1.15 | Deferred by owner decision; nothing blocked or reduced in scope |


## v1.14.1 hardening — the next release

Ten items, every one of them debt this cycle surfaced or touched:

| Theme | Items |
|---|---|
| Security | **#316** merge gate lacks an `authorAssociation` filter · **#273** rate limiter trusts the first `X-Forwarded-For` hop · **#253** guard‑destructive bypasses · **#179** secret‑scanning toggles (owner UI action) |
| Tooling reliability | **#319** CI has no retry for the Vitest teardown race · **#280** freshness self‑test · **#246** AI‑config drift check · **#234** angular‑eslint adoption |
| Content / dependencies | **#27** German translation · **#53** python 3.14 base image (**upstream‑blocked**: no `lxml` wheel) |

## Conventions

Status moves **immediately** when a PR merges or an issue is implemented — together with its statistics (tokens, processing time, review rounds). A board that lags reality is worse than no board.
