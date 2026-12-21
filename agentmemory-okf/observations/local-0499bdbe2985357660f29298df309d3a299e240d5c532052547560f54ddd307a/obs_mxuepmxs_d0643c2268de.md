---
type: CommandRun
title: Viewed DESIGN.md lines 120-316 for amazon-access session and security design
description: Terminal command executed in ~/.hermes/kanban/workspaces/t_f40bd249/amazon-access
resource: agentmemory://observation/obs_mxuepmxs_d0643c2268de
tags: ["Interactive login flow", "Session persistence", "Keychain secret storage", "Playwright browser automation", "Cookie management", "Purchasing guardrails", "commandrun"]
timestamp: 2026-12-19T12:42:03.232128+00:00
source: agentmemory
session_id: local-0499bdbe2985357660f29298df309d3a299e240d5c532052547560f54ddd307a
importance: 5
confidence: 1
---
# Summary

Read the middle portion of DESIGN.md detailing the amazon-access authentication architecture. The document specifies a headed Playwright browser flow for one-time login where the human handles password and MFA, cookie extraction filtered to amazon.*, Keychain-backed session storage via SessionStore, and strict invalidation rules. It also begins section 6 on purchasing guardrails enforced at the tool layer.

## Facts
- Command: sed -n 120,316p DESIGN.md, duration 130ms, status ok
- Section 5 covers interactive login (5.1), session usage (5.2), and invalidation (5.3)
- Login creates temp profile dir via tempfile.mkdtemp(prefix="amazon-login-"), mode 0700, never on synced/Samba mount
- Playwright launch_persistent_context with headless=False opens https://www.amazon.com/gp/css/homepage.html; human completes MFA
- Cookies filtered to amazon.* extracted, persisted via SessionStore.save() to Keychain, then profile dir deleted with shutil.rmtree
- Session load refuses on region/user_agent mismatch (T5); cookies refreshed after successful runs as Amazon rotates at-acbus/x-acbus
- Invalidation triggers: logout, liveness probe failure, password change/account lock, 3 consecutive auth failures, region/user-agent mismatch, schema version mismatch
- Section 6 introduces purchasing guardrails enforced in the tool layer, not prompt text

## Concepts
- Interactive login flow
- Session persistence
- Keychain secret storage
- Playwright browser automation
- Cookie management
- Purchasing guardrails

## Files
- `~/.hermes/kanban/workspaces/t_f40bd249/amazon-access/DESIGN.md`

_Importance: 5 · Confidence: 1_
