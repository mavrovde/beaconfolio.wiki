# Delivery KPIs

Release-over-release measurements for **Beaconfolio**, mirrored from `docs/retrospectives/README.md`. Every number here is produced by an **executable convention** — anyone can re-derive it from the repository, and the caveats travel with the figures rather than being dropped for a cleaner table.

---

## The scoreboard

| KPI | v1.12.0 | v1.13.0 | v1.14.0 | Direction |
|---|---:|---:|---:|:--|
| **Mean review rounds** | 2.40 | 3.13 | **1.82** | ↓ better |
| **Approved on round 1** | 20 % | 0 % | **27 %** | ↑ better |
| **Rework share of verdicts** | 58 % | 68 % | **45 %** | ↓ better |
| **"Claim not measured" findings** | 9 ¹ | 12 | **4** | ↓ better |
| **Median files per PR** | 17 | 14 | **20** | context |
| **PRs merged** | 10 | 16 | 11 | context |
| **Verdicts (canonical heading)** | — ² | 50 | 20 | context |
| **Merges on a stale approval** | not measured | not measured | **4 of 10** ³ | ↓ better |
| Tokens | 9.07 M ⁴ | not recorded | **8.38 M** ⁵ | context |
| Agent time | 28.1 h ⁴ | 23.5 h ⁶ | **35.5 h** ⁵ | context |

¹ Blocker-only; v1.13.0 and v1.14.0 count blocker **+ major**, so the last two are comparable with each other, not with v1.12.0.
² v1.12.0's verdict headings predate the mandated form; a canonical re-count would undercount that window.
³ First measured at v1.14.0 — the instrument had to be built (see below). It is a *new* KPI, not a regression from a prior figure.
⁴ Console session estimates, not board fields.
⁵ Recorded board fields, not estimates. Includes **#310, still In Progress**, whose 2 900 k / 640 min covers host work that has not shipped.
⁶ Wall-clock tag→tag, a different measure from agent time.

---

## What the trend actually says

**Reviews got faster on bigger changes.** Mean rounds fell from 3.13 to 1.82 while the median PR grew from 14 to 20 files. Fewer rounds on larger diffs is the combination that matters; either one alone can be gamed.

**The gates built by the previous retrospective worked.** v1.13.0's headline defect class — a documented setting that never reaches the running container — produced four blockers that cycle. In v1.14.0 it produced **zero**, and every mention of that lint in the eleven PR threads is a passing report. That is the clearest evidence in this table that converting a lesson into an executable check changes outcomes.

**One clause failed, and it is the important one.** v1.13.0's retrospective predicted zero merges on a stale approval. v1.14.0 measured **4 of 10** — and one Dependabot PR merged with **no verdict at all**. The gate was never broken; it was routed around by merging fixes that no approval covered. All three round-1 approvals are themselves stale merges, so even the improved round-1 rate is partly an artifact of approving early and merging the fixes unreviewed.

---

## How each KPI is measured

| KPI | Method |
|---|---|
| Mean rounds · round-1 rate · verdicts | Replay every PR merged **between the tags**; count bodies whose **first non-empty line** carries a canonical verdict marker. Both streams (reviews *and* comments) — this repo's sanctioned verdict is often a comment. |
| Rework share | `(verdicts − PRs) ÷ verdicts` — measured in verdicts, not tokens. v1.12.0's originally published 75 % was token-based and was re-derived under this definition. |
| "Claim not measured" findings | Review findings where a stated claim did not survive measurement. Severity population must be stated: blocker-only vs blocker + major. |
| Merges on a stale approval | Replay each thread **as it stood at its own `mergedAt`** through the merge gate. A merge counts as stale if the newest APPROVE predates any commit in the PR. |
| Tokens · agent time | Project 3 fields, filled at close-the-loop. Not the `Review rounds` field — that disagreed with the thread the one time it was filled (5 recorded vs 3 posted), so **the thread is the instrument**. |

---

## Predictions, and whether they held

A prediction with no falsification clause is decoration. Each release records one; the next release checks it in public.

### v1.13.0 → checked at v1.14.0

| Clause | Target | Measured | Verdict |
|---|---|---|:--|
| Class-A findings (knob never reaches container) | 0 | 0 | ✅ |
| Round-1 approvals | ≥ 20 % | 27 % | ✅ |
| Mean rounds | ≤ 2.8 | 1.82 | ✅ |
| Merges on a stale approval | 0 | **4 of 10** | ❌ |

Three of four. The failure was not predicted by the falsification clause, which is itself a finding: the clause watched for *rounds staying high*, not for the gate being bypassed.

### v1.14.0 → to be checked at v1.15

- Zero merges whose newest APPROVE predates a commit.
- Zero PRs merged with no verdict.
- Zero merged-result findings (defects that appear only when two green branches combine).
- Class-F blocker + major ≤ 2.
- Project 3 `Review rounds` filled, or the column retired.

**Falsification clause**: clauses 1 and 3 can reach zero because the gate is *routed around* rather than satisfied — so measure merge provenance first (`mergedBy` plus delta-confirm), and report web-UI merges as **unmeasured**, never as a pass.

---

## Why the numbers move between publications

Twice now a published figure has been corrected rather than quietly restated, and both corrections are recorded:

- **v1.13.0** was published as mean 3.00 / 32 negative verdicts, then corrected to **3.13 / 33** — the matcher missed two `⛔ REJECTED` headings that carried no marker token.
- **v1.14.0's** corpus moved when release PR #327 merged mid-analysis, shifting four published numbers.

The rule that came out of it: **quote a number with the scope that produced it.** A bare figure with no stated corpus is not a measurement.
