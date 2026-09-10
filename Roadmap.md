# Roadmap

Live state: the [project board](https://github.com/users/mavrovde/projects/3). This page is the thematic view; the board is the source of truth. **All 79 tracked items sit on a release rail** (11 rails). Reserved empty milestone: *Mobile devices integration*.

## Status: LIVE 🟢
**beaconfolio.com serves v1.14.0** (cutover 2026-09-10): hardened host (key-only SSH, ufw, fail2ban), multi-tenant Caddy edge, Let's Encrypt, merge→live pipeline proven end-to-end, Live Freshness green. Owner profile + 25 posts replicated from LinkedIn same day.

## Shipped rails (28/28)
| Release | Shipped | Theme |
|---|---|---|
| v1.11.1 | 2026-09-05 | PR quality gates, guard hardening, AI-config toolkit |
| v1.12.0 | 2026-09-06 | the general-portfolio pivot (demo persona, site config) |
| v1.13.0 | 2026-09-07 | job-search CRM: pipeline board, translations, notifications |
| v1.14.0 | 2026-09-09 | reach: SEO/schema.org, analytics, tailored links, AI discoverability, Vitest 5 |

## Upcoming rails
| Release | Done | Theme |
|---|---|---|
| v1.14.1 | 1/10 | hardening: security/tooling debt (#316 #273 #326 #324 …) |
| v1.14.2 | 2/13 | cutover close-out: runbook ACs, edge-as-code #338, session-experience fixes #333–#337, hook cwd-misfire #353 |
| v1.15 | 1/14 | platform: feature flags, i18n, provider abstraction, ADMIN_USERNAME #332 |
| v1.15.1 | 0/2 | themes #339 (5 admin-picked presets) + Google Analytics reports in admin #340 |
| v1.16.0 | 0/12 | **Social integration**: research gate #349 → OAuth framework #341 (with per-network scheduled auto-sync) → providers: LinkedIn #342, GitHub #343, GitLab #344, XING #345, Facebook #346, X #347, Monster #348, Google #350, Apple #351 |
| v1.17.0 | 0/1 | **AI providers integration**: pluggable LLM layer #352 — OpenAI, Anthropic, xAI/Grok beside Gemini + Ollama |

Recorded effort across the shipped work: **26.6M tokens · 98.1h** (per-item statistics on the board).
