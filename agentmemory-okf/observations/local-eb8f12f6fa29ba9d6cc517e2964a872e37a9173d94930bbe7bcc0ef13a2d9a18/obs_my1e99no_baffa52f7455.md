---
type: FileRead
title: Read amazon-access skill README.md
description: Operator guide for guarded Amazon account access skill
resource: agentmemory://observation/obs_my1e99no_baffa52f7455
tags: ["Amazon account access", "guarded checkout", "OS keychain secrets", "confirmation tokens", "fileread"]
timestamp: 2026-12-24T10:03:42.756284+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 4
confidence: 1
---
# Summary

Viewed the README.md of the integrations:amazon-access skill, which documents a guarded Amazon account access tool. It provides read-only order lookup and a human-confirmation-gated purchase flow, with all secrets in the OS keychain under service hermes-amazon.

## Facts
- Skill provides OS-keychain session storage, read-only order lookup, and deny-by-default ordering flow requiring human confirmation token
- Commands: amazon-orders list/details (read-only), amazon-access preview (no write), amazon-access place (requires --token)
- Secrets stored under OS keychain service "hermes-amazon" (session.cookies, session.meta, confirm.hmac_key)
- Python ≥3.10, offline commands need no third-party deps; playwright is browser extra
- Full design contract (GR-01..GR-18, FM-01..FM-25) lives in DESIGN.md
- Source layout under src/amazon_access/ with modules for secrets, session, config, login, confirm, ledger, audit, checkout, parsing, orders, locks, cli
- Every command exits with documented exit codes

## Concepts
- Amazon account access
- guarded checkout
- OS keychain secrets
- confirmation tokens

## Files
- `references/README.md`

_Importance: 4 · Confidence: 1_
