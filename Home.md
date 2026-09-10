# Beaconfolio Wiki

Operational knowledge for **Beaconfolio** — the open engineering-portfolio and job-search-CRM product — **LIVE at [beaconfolio.com](https://beaconfolio.com)** since 2026-09-10 (v1.14.0, auto-deploying pipeline).

## Delivery

- **[[Delivery KPIs|Delivery-KPIs]]** — release-over-release scoreboard, how each KPI is measured, and every prediction checked in public.
- **[[Roadmap]]** — where the product is going, rail by rail, and the three arcs that define it.
- **[[Execution Board|Execution-Board]]** — the live snapshot: 22 of 51 items done, what is in flight, what is queued.
- **[[Costs]]** — delivery cost per item, where the spend actually goes, and the cost discipline in the config.

## Releases

- **[[v1.14.0|Release-v1.14.0]]** — *shipped 2026-09-09*: reach — SEO/schema.org, tailored links, AI discoverability, analytics, Vitest 5, de-branding, cover artwork, deployment process.
- **[[v1.13.0|Release-v1.13.0]]** — *shipped 2026-09-07*: the CRM half — pipeline, interviews, notifications, transparent translation.

## Operations

- **[[Repository Images|Repository-Images]]** — the social preview, README banner and site `og:image`: what each one is, the one step only the owner can do, and how to regenerate the artwork for a fork.
- **[[Production Deployment|Production-Deployment]]** — the panel-free SSH deployment runbook for a
  **shared, multi-project** Linux host: the owner cutover checklist (what to prepare before you
  start), host preparation and hardening, SSH keys and certificates, shared edge routing and port
  management, Docker discipline across tenants, **TLS issuance and automatic renewal**, first
  deploy, the automated rollout, logs and observability, backup/restore, and a risk register with
  mitigations.

## Conventions

- The wiki documents the **product**. Deployment-specific values — domains, IP addresses,
  credentials — appear only as placeholders such as `<your-domain>`; never real instance data and
  never secrets.
- In-repo `docs/` stays the developer-facing reference; the wiki carries operational runbooks and
  researched articles. Where both cover a topic, the repo doc is canonical for code behaviour and
  the wiki for operations.
- Pages here are mirrored from `docs/wiki/` in the repository, so a change lands in a reviewed PR
  first and is copied here after merge.
