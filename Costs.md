# Costs

Delivery cost by work item, 2026‑09‑08. **All figures are session estimates** — the board's `Tokens (k)` / `Time (min)` fields were empty repo‑wide until the v1.13.0 retrospective measured that gap; they are now filled going forward, and back‑filled for recent work.

## Totals

**≈21.5 M tokens · ≈66 h of agent processing** across 22 delivered items, three shipped releases and one in flight.

## The ten most expensive items

| Item | Tokens | Time | Note |
|---|---:|---:|---|
| #265 release roadmap + #291 retro process | ~4.6 M | ~9.3 h | Nine review rounds on the retrospective process alone |
| #247 job‑search pipeline | ~3.6 M | ~8.8 h | Four phases: board, calendar, reminders, CV variants |
| #310 deployment process | ~2.9 M | ~10.7 h | 1 460‑line runbook + multi‑project host design |
| #71 SEO & schema.org | ~2.0 M | ~7.4 h | Two review rounds, live before/after timeout measurement |
| #66 demo persona | ~1.6 M | ~3.8 h | Anonymization across content and assets |
| #69 recruiter inbox | ~1.5 M | ~3.9 h | The hub every later CRM feature plugs into |
| #248 transparent translation | ~1.4 M | ~6.0 h | Four rounds; each found a distinct defect class |
| #309 Vitest 5 | ~1.4 M | ~5.7 h | Runner major + a coverage gate that gated nothing |
| #260 integration/perf tier | ~1.3 M | ~3.3 h | WireMock virtualization, fault injection |
| #313 de‑branding | ~0.4 M | ~1.9 h | Three rounds; guard rewritten twice — an include list of "surfaces we guard" fails open |

## Cycle comparison

v1.13.0: 50 verdicts / 16 PRs, mean **3.13** rounds, **0 %** approved round 1. v1.14 so far: 7 reviewed PRs, mean **1.9**, **43 %** round 1 — the prediction (≥20 % / ≤2.8) is being met, and the gates the last retrospective added are the visible reason.

## Where the money actually goes

**Rework dominates.** In v1.13.0, 50 review verdicts across 16 PRs meant a **68 % rework share** — most spend is second and third rounds, not first drafts.

That is not waste in itself: **zero** of the 33 change‑requesting rounds came back empty; every one reproduced a real defect. The lever is not fewer reviews but the same defect caught one layer earlier — which is why each retrospective converts recurring findings into gates (compose‑env lint, coverage thresholds, merge‑gate fixes) rather than into advice.

## Cost discipline in the config

- **Local‑first AI**: Ollama by default, paid APIs only when a key is explicitly configured. Rule 10 forbids any test or CI path from reaching a paid service with a real credential — a leak there bills on every pipeline run.
- **No unbounded fleets**: a hard cap of two parallel agents.
- **Gates over reviews** where a machine can decide: every lint that lands removes a class of review round permanently.
