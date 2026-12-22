---
type: task
title: Amazon access credentials and session safety design document
description: Task t_9f86a4a2, child of t_792c9df4 "Amazon access"
resource: agentmemory://observation/obs_mxuebozx_e93e82f83d24
tags: ["Browser automation security design", "OS secret store / Keychain integration", "Deny-by-default purchase confirmation", "Idempotency ledger", "Threat modeling", "task"]
timestamp: 2026-12-19T12:31:12.717877+00:00
source: agentmemory
session_id: local-b9b17ad804bc7de3cea1c296259f6374a67493d1823e2497d51f28c924347c60
importance: 7
confidence: 1
---
# Summary

A design contract document was produced for Amazon access integration, defining a security-first architecture where the agent uses browser automation against amazon.com with a human-established session. Credentials never touch the agent or disk outside the OS Keychain, purchases are deny-by-default with confirmation tokens, and a 10-threat model with specific mitigations governs the implementation. The skeleton is implemented with 34 passing offline tests.

## Facts
- Task t_9f86a4a2 status: design + secret-storage skeleton implemented in src/amazon_access/, 34 tests passing offline
- Approach: browser automation against amazon.com using the user's own interactively-established session; no scraping selectors, adapter-swappable (Playwright → Selenium/CDP)
- Hard rule: agent never sees or stores Amazon password; login performed by human in real browser; agent only detects signed-in state
- Hard rule: no Amazon credential, cookie, or OTP seed written to file, env file, log, kanban comment, git object, or process-wide config; only OS secret store (Keychain)
- Service name for Keychain items: hermes-amazon; SecretName enum in src/amazon_access/secrets.py is single source of truth
- Secret names: session.cookies (JSON array of amazon.* cookies), session.meta (schema version, region, timestamps)
- Purchases deny-by-default: dry run unless human-supplied summary-bound confirmation token present
- Threat model covers T1-T10 including disk theft, secret commit, prompt injection, captcha bypass, session theft, double orders, audit tampering, lockout, read-only violations, concurrent races
- Mitigations include Keychain ACL, .gitignore, per-order confirmation tokens, spend caps, idempotency ledger, HMAC hash chain audit log, single-flight lock file
- Sibling cards: t_8c9c784f (research), t_e9953b8d (read-only lookup), t_f40bd249 (guarded ordering), t_f7cbf429 (packaging)

## Concepts
- Browser automation security design
- OS secret store / Keychain integration
- Deny-by-default purchase confirmation
- Idempotency ledger
- Threat modeling

## Files
- `src/amazon_access/secrets.py`
- `src/amazon_access/`

_Importance: 7 · Confidence: 1_
