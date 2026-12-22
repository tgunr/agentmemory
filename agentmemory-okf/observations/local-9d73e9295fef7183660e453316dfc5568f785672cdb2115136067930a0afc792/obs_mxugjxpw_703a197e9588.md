---
type: FileRead
title: Viewed amazon-access skill README
description: references/README.md operator guide for guarded Amazon account access
resource: agentmemory://observation/obs_mxugjxpw_703a197e9588
tags: ["deny-by-default ordering flow", "OS-keychain session storage", "human confirmation token", "amazon-access skill", "fileread"]
timestamp: 2026-12-19T13:33:36.500792+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 4
confidence: 1
---
# Summary

The agent viewed the operator README for the amazon-access skill, which describes a guarded Amazon account access system. The skill provides read-only order lookup via amazon-orders and a deny-by-default ordering flow where purchases only proceed after a human confirms the exact order summary. It includes detailed module layout, setup instructions, and OS secret store configuration under service hermes-amazon.

## Facts
- Skill name: amazon-access; file: references/README.md
- Purpose: guarded Amazon account access for the agent with OS-keychain session storage, read-only order lookup, and deny-by-default ordering requiring human confirmation of exact order summary
- Design contract lives in DESIGN.md with threat model, secret inventory, guardrail IDs GR-01…GR-18, failure modes FM-01…FM-25
- Commands: amazon-orders list/details (read-only), amazon-access preview (no purchase), amazon-access place (purchase requires human token)
- Module layout under src/amazon_access/: secrets.py, session.py, config.py, login.py, confirm.py, ledger.py, audit.py, checkout_model.py, checkout_parse.py, checkout.py, html_page.py, playwright_page.py, htmldom.py, parsing.py, orders.py, readonly.py, browser.py, lookup.py, locks.py, cli.py
- Setup: uv venv + uv pip install -e '.[browser,test]', Python ≥ 3.10, playwright install chromium for live lookup/ordering
- OS secret store service: hermes-amazon; secrets include session.cookies, session.meta, confirm.hmac_key
- Outputs are structured JSON (--json) or short human summary; raw HTML never returned; every command exits with documented code

## Concepts
- deny-by-default ordering flow
- OS-keychain session storage
- human confirmation token
- amazon-access skill

## Files
- `references/README.md`

_Importance: 4 · Confidence: 1_
