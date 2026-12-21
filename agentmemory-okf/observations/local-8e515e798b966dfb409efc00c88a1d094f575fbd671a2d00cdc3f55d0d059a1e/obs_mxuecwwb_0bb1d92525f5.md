---
type: FileRead
title: Amazon access DESIGN.md security architecture read
description: Read kanban workspace design document for task t_9f86a4a2 (child of t_792c9df4 "Amazon access")
resource: agentmemory://observation/obs_mxuecwwb_0bb1d92525f5
tags: ["browser automation security", "OS secret store / Keychain integration", "threat model", "idempotency ledger", "HMAC hash chain audit log", "deny-by-default purchases", "SecretName enum", "fileread"]
timestamp: 2026-12-19T12:32:09.611059+00:00
source: agentmemory
session_id: local-8e515e798b966dfb409efc00c88a1d094f575fbd671a2d00cdc3f55d0d059a1e
importance: 6
confidence: 1
---
# Summary

The agent read the DESIGN.md contract for the Amazon access task, which defines a security-first architecture for browser-based Amazon automation. The document establishes hard rules around credential handling (OS secret store only, no passwords or OTPs for the agent), a ten-item threat model with mitigations, and deny-by-default purchase behavior requiring human confirmation tokens.

## Facts
- Task t_9f86a4a2 status: design + secret-storage skeleton implemented in src/amazon_access/, 34 tests passing offline
- Sibling cards: t_8c9c784f (approach research), t_e9953b8d (read-only lookup), t_f40bd249 (guarded ordering), t_f7cbf429 (packaging)
- Approach: browser automation against amazon.com using the user's own interactively-established session; adapter-swappable (Playwright/Selenium/CDP)
- Hard rules: agent never sees/stores Amazon password, never receives OTP, no Amazon credential/cookie/OTP seed written to file/env/log/kanban/git/process config; only durable home is OS secret store
- Keychain service name: hermes-amazon; src/amazon_access/secrets.py::SecretName enum is single source of truth, store rejects other names
- Purchases deny-by-default: dry run unless human-supplied summary-bound confirmation token present
- Threat model lists T1-T10 with mitigations including Keychain encrypted storage, confirmation tokens, spend caps, idempotency ledger, HMAC hash chain audit log (audit.chain_key, 0600), single-flight lock file, read-only route allowlist

## Concepts
- browser automation security
- OS secret store / Keychain integration
- threat model
- idempotency ledger
- HMAC hash chain audit log
- deny-by-default purchases
- SecretName enum

## Files
- `/home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/DESIGN.md`

_Importance: 6 · Confidence: 1_
