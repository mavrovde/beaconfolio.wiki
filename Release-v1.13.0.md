# Release v1.13.0 — the CRM half of the product

**Shipped 2026‑09‑07** · tag `v1.13.0` · merge `28627ec` · [release page](https://github.com/mavrovde/beaconfolio/releases/tag/v1.13.0) · [retrospective](https://github.com/mavrovde/beaconfolio/blob/main/docs/retrospectives/v1.13.0.md)

Pipeline: **22/22 jobs green** (Docker E2E + WireMock integration tier included). Four images published (`beaconfolio-{backend,frontend,admin-frontend,proxy}:1.13.0`). Security: **GO** — zero open alerts across CodeQL, Dependabot and secret scanning.

## What shipped

| Issue | Delivered |
|---|---|
| **#247** | Job-search pipeline in the admin panel — opportunities board, interview calendar with `.ics` export, reminder emails, CV variants per opportunity |
| **#69 / #271** | Recruiter inbox completion: hire‑me CTA + availability indicator on the public site |
| **#262** | Bundled email: Mailpit in the dev and integration stacks, one SMTP transport, opt‑in prod relay |
| **#263** | Pluggable notification channels — Telegram first, provider‑agnostic webhook, WhatsApp documented‑deferred |
| **#248** | Transparent translation of recruiter messages — local Ollama by default, Gemini when configured; the original is never mutated |
| **#288** | Database default renamed to the product (`mavrov` → `beaconfolio`) — **breaking for pre‑existing volumes**, which must pin `POSTGRES_DB=mavrov` |
| **#276–#279** | Pipeline correctness: zoneless CD lint widened to the admin app, idempotent promote, origin‑preserving source, double‑submit guard |

## Numbers

- **16 PRs merged** between the v1.12.0 and v1.13.0 tags.
- **50 review verdicts**, mean **3.13 rounds**, **0 %** approved on round 1, **68 %** rework share.
- Every merge behind an independent `pr-reviewer` APPROVE (rule 13, no carve‑outs).

## What the release taught (and enforced)

The retrospective turned findings into gates rather than advice:

- **The merge gate had two false‑allow shapes** — an author's fix report opening with `APPROVED`, and a `⛔ REJECTED` heading whose only marker was the prose "expect to approve immediately". Both are now denied and mutation‑pinned.
- **`scripts/check_compose_env.sh`** (new): a documented `Settings` knob must reach the backend container in *both* compose files — the class that cost four blockers this cycle. It found two live drifts the moment it existed.
- **`scripts/run_frontend_suites.sh`** (new): the Vitest worker‑teardown race had hard‑failed the pre‑push gate at 337/337 tests passing.
- **The telemetry instrument itself was wrong** — the counting convention both over‑ and under‑counted, and the release's apparent "only round‑1 approval" was actually a three‑round PR whose rejection heading the tooling could not read.

**Prediction on record for v1.14**: ≥20 % round‑1 approvals, mean ≤2.8 rounds, zero compose‑env‑class findings, zero merges on a stale approval — with a falsification clause.

## Deployment status

Images are published; the live host is **not** rolled. `Roll Out To Prod Host` reports success as a guarded no‑op while the `DEPLOY_*` secrets are absent — see [[Production Deployment|Production-Deployment]] for the cutover.
