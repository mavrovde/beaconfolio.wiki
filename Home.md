# Hirefolio Wiki

Operational knowledge for **Hirefolio** — the open engineering-portfolio and job-search-CRM product.

## Pages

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
