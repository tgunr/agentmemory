---
type: CommandRun
title: Extracted browser_vault_enter_code source for OTP flow review
description: execute_code ran grep on browser_vault_tool.py
resource: agentmemory://observation/obs_mxypdge9_5b03637c7a52
tags: ["two-factor authentication / OTP", "browser vault", "supervisor socket", "nonce / pinned page session", "code minting vs user prompt", "commandrun"]
timestamp: 2026-12-22T12:51:35.361034+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

The agent retrieved the source of browser_vault_enter_code via a terminal grep executed through execute_code. The code shows the second-factor OTP flow: server-side minting for saved logins, user prompt otherwise, delivery over the supervisor socket, and nonce-protected pinned page sessions. This matters for understanding how one-time codes are handled without leaking them into conversation.

## Facts
- Function browser_vault_enter_code is defined at line 651 of ~/.hermes/hermes-agent/tools/browser_vault_tool.py
- Saved logins with authenticator seed get codes minted server-side; otherwise user is prompted on their surface
- The code enters the page over the supervisor socket and never enters the conversation
- A saved login's code is only minted on its saved origin(s)
- Helper _enter_code_on_page inspects the page for a code field under a nonce and writes the minted or user-provided code
- Uses secrets.token_hex(8) nonce and _stamps_removed for session security
- Imports agent.redact, agent.vault_backends.unlock, agent.vault_login_classifier modules

## Concepts
- two-factor authentication / OTP
- browser vault
- supervisor socket
- nonce / pinned page session
- code minting vs user prompt

## Files
- `~/.hermes/hermes-agent/tools/browser_vault_tool.py`

_Importance: 5 · Confidence: 1_
