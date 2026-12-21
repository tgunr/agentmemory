---
type: task
title: Researched Amazon access paths and wrote RECOMMENDATION.md
description: kanban_complete task t_8c9c784f finished, artifact attached
resource: agentmemory://observation/obs_mxue5x71_e9a08aef33c2
tags: ["Amazon access API research", "Playwright automation", "human-in-the-loop checkout", "Privacy Central order history export", "Amazon Conditions of Use Agent Terms", "kanban task completion", "task"]
timestamp: 2026-12-19T12:26:43.405065+00:00
source: agentmemory
session_id: local-dcd7d1fd31e7102b2430a704ec898eadc97eb1da843753758584f77d1ff7ea90
importance: 6
confidence: 1
---
# Summary

Completed a kanban task researching programmatic Amazon access. Concluded no consumer order/checkout API exists and recommended deterministic headed Playwright on a dedicated persistent profile with human handoff for OTP/CAPTCHA and the final Place Order click, plus Amazon Privacy Central "Your Orders" ZIP as read-only history backfill. All findings, rejected alternatives, third-party repo status, Conditions-of-Use Agent Terms compliance, dependencies, risk ranking, and POC snippets were written to RECOMMENDATION.md.

## Facts
- Chosen approach: Playwright headed persistent profile + human-in-the-loop checkout; Privacy Central export for history backfill
- Legal basis: Amazon.com Conditions of Use: License and Access + Agent Terms (Agent/[agent name] UA, no CAPTCHA circumvention, no human-mimicking)
- Rejected: SP-API (seller-scoped), Creators API / PA-API (catalog only, PA-API 403 since 2026-08-10), Amazon Pay (merchant-side), stealth/CAPTCHA-solving automation (ToS violation), third-party MCPs as core
- Third-party status checked 2026-12-19 via GitHub API: madebydia archived; mikeharty experimental; rigwild ordering fake; marcusquinn active (29 stars, push 2026-12-19)
- Verification: POC snippets AST-parsed OK; export normalizer ran against synthetic Retail.OrderHistory ZIP (1 row parsed); Playwright snippet not executed (no browser/profile on host)
- Artifact RECOMMENDATION.md (11997 bytes) stored at /home/davec/.hermes/kanban/attachments/t_8c9c784f/RECOMMENDATION.md

## Concepts
- Amazon access API research
- Playwright automation
- human-in-the-loop checkout
- Privacy Central order history export
- Amazon Conditions of Use Agent Terms
- kanban task completion

## Files
- `/home/davec/.hermes/kanban/workspaces/t_8c9c784f/RECOMMENDATION.md`
- `/home/davec/.hermes/kanban/attachments/t_8c9c784f/RECOMMENDATION.md`

_Importance: 6 · Confidence: 1_
