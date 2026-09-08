# Execution board

Snapshot of [Project 3](https://github.com/users/mavrovde/projects/3), 2026‑09‑08. **26 of 53 items done.** Every item carries its own `Tokens (k)` / `Time (min)` statistics, updated the moment it lands.

## By rail

| Rail | Done | Total | State |
|---|---:|---:|---|
| v1.11.1 | 5 | 5 | ✅ shipped |
| v1.12.0 | 5 | 5 | ✅ shipped |
| v1.13 CRM | 10 | 10 | ✅ shipped — #265 (cross-release tracker) and #70 (remaining work) were moved off this rail, which had made a shipped release read as incomplete |
| v1.14 reach | 5 | 9 | 🚧 active — #252 in progress, three queued |
| fresh‑server deploy | 1 | 3 | 🔓 owner‑gated (#61, #112) |
| v1.15 platform | 0 | 10 | ⏳ queued — now includes #70's public self-service booking |
| hygiene | 0 | 9 | ⏳ continuous — #316 and #319 added from this cycle |
| backlog | 0 | 1 | ⏳ upstream‑blocked (#53) |

## v1.14 detail

| Issue | Status | Notes |
|---|---|---|
| #71 SEO & schema.org | ✅ Done | Validator‑clean structured data; fixed a canonical link that never reached SSR output |
| #309 Vitest 5 | ✅ Done | Coverage gate made real (was passing at 84 %) |
| #310 Deploy process | 🚧 In progress | In‑repo half merged; wiki page, rehearsal and cutover are owner‑gated |
| #313 De‑branding | ✅ Done | PR #318 — guard rewritten twice until it fails closed; 13 branded files caught in the reviewer's positive control |
| #311 Marketing cover | ✅ Done | PR #320 — deterministic renderer, PNG chunk allowlist, 16-case self-test |
| #252 AI discoverability | 🚧 In progress | llms.txt, JSON Resume endpoint, AI-crawler policy |
| #250 Tailored links | ⏳ Todo | `/for/:slug` per‑application view |
| #252 AI discoverability | ⏳ Todo | llms.txt, JSON Resume endpoint |
| #249 Engagement analytics | ⏳ Todo | Private admin dashboard |
| #264 Voice channel | ⏳ Todo | Browser voice → local Whisper → inbox |

## Open security and tooling items

**#316** merge gate lacks an `authorAssociation` filter · **#319** CI has no retry for the Vitest teardown race · **#273** rate limiter trusts the first `X-Forwarded-For` hop · **#179** secret‑scanning non‑provider patterns (owner UI toggle) · **#253** guard‑destructive bypasses.

## Conventions

Status moves **immediately** when a PR merges or an issue is implemented — together with its statistics (tokens, processing time, review rounds). A board that lags reality is worse than no board.
