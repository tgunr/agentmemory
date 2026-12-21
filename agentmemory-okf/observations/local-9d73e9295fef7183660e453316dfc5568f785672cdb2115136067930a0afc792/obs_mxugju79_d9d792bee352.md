---
type: Search
title: amazon-access skill documentation retrieved
description: Viewed skill_view output for Amazon order lookup and confirmed ordering
resource: agentmemory://observation/obs_mxugju79_d9d792bee352
tags: ["amazon-access", "Amazon order lookup", "order confirmation guardrail", "browser automation", "search"]
timestamp: 2026-12-19T13:33:31.941918+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the full amazon-access skill definition, including its entry points, safety rules, prerequisites, and linked reference files. This documents how to read Amazon orders read-only and how to place orders only after human confirmation via a single-use token.

## Facts
- Skill name: amazon-access; description: Use when reading Amazon orders or buying with confirmation
- Tags: amazon, shopping, orders, browser-automation, keychain, guardrails
- Related skills: browser-authentication, web-scraping, secret-hygiene
- Entry points include amazon-orders list/details, amazon-access preview/confirm/place/login/logout/revoke/panic/ledger/audit-verify
- Key rules: read-only commands are safe freely; place requires a human-minted single-use token; never solve captcha/OTP; exit 8 means do not retry
- Skill path: integrations/amazon-access/SKILL.md; skill dir: /home/davec/.hermes/skills/integrations/amazon-access
- Linked files: references/DESIGN.md, references/README.md, scripts/offline_demo.py
- Tool call succeeded (status ok, duration 160 ms), no error

## Concepts
- amazon-access
- Amazon order lookup
- order confirmation guardrail
- browser automation

## Files
- `integrations/amazon-access/SKILL.md`
- `/home/davec/.hermes/skills/integrations/amazon-access`
- `references/DESIGN.md`
- `references/README.md`
- `scripts/offline_demo.py`

_Importance: 5 · Confidence: 1_
