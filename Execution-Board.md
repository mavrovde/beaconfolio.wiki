# Execution board

Snapshot of [Project 3](https://github.com/users/mavrovde/projects/3), 2026‑09‑08. **22 of 51 items done.**

## By rail

| Rail | Done | Total | State |
|---|---:|---:|---|
| v1.11.1 | 5 | 5 | ✅ shipped |
| v1.12.0 | 5 | 5 | ✅ shipped |
| v1.13 CRM | 10 | 12 | ✅ shipped (#265 roadmap tracker and #70 interview scheduling stay open by design) |
| v1.14 reach | 2 | 9 | 🚧 active — #310 in progress, #313/#311 in flight, four queued |
| fresh‑server deploy | 1 | 3 | 🔓 owner‑gated (#61, #112) |
| v1.15 platform | 0 | 9 | ⏳ queued |
| hygiene | 0 | 7 | ⏳ continuous |
| backlog | 0 | 1 | ⏳ upstream‑blocked (#53) |

## v1.14 detail

| Issue | Status | Notes |
|---|---|---|
| #71 SEO & schema.org | ✅ Done | Validator‑clean structured data; fixed a canonical link that never reached SSR output |
| #309 Vitest 5 | ✅ Done | Coverage gate made real (was passing at 84 %) |
| #310 Deploy process | 🚧 In progress | In‑repo half merged; wiki page, rehearsal and cutover are owner‑gated |
| #313 De‑branding | 🔁 In review | PR #318 — guard hardened after two review rounds |
| #311 Marketing cover | 🚧 In progress | Social preview + README banner, product‑branded |
| #250 Tailored links | ⏳ Todo | `/for/:slug` per‑application view |
| #252 AI discoverability | ⏳ Todo | llms.txt, JSON Resume endpoint |
| #249 Engagement analytics | ⏳ Todo | Private admin dashboard |
| #264 Voice channel | ⏳ Todo | Browser voice → local Whisper → inbox |

## Open security and tooling items

**#316** merge gate lacks an `authorAssociation` filter · **#319** CI has no retry for the Vitest teardown race · **#273** rate limiter trusts the first `X-Forwarded-For` hop · **#179** secret‑scanning non‑provider patterns (owner UI toggle) · **#253** guard‑destructive bypasses.

## Conventions

Status moves **immediately** when a PR merges or an issue is implemented — together with its statistics (tokens, processing time, review rounds). A board that lags reality is worse than no board.
