---
type: CommandRun
title: Explored vault CLI add command implementation
description: grep of hermes-agent vault.py and related docs/settings
resource: agentmemory://observation/obs_mxymzdm1_cadf4607fb36
tags: ["vault CLI", "secret management", "OTP two-factor authentication", "hermes-agent", "interactive CLI", "encrypted at rest", "commandrun"]
timestamp: 2026-12-22T11:44:39.337408+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

The agent ran a Python script using hermes_tools.terminal to grep through the hermes-agent codebase, focusing on the vault CLI add command. The output revealed the _cmd_add function implementation which handles interactive addition of vault items (login, payment, address) with secure password entry and optional OTP secrets. The full output was truncated, so subsequent grep results for desktop settings, documentation, and security env_passthrough are not visible.

## Facts
- _cmd_add defined at line 29 in ~/.hermes/hermes-agent/hermes_cli/vault.py
- Imports LOGIN_IDENTIFIER_TYPES, VAULT_KINDS, VaultError, get_vault_store from agent.vault_store
- Supports vault item kinds: login, payment, address (from VAULT_KINDS)
- Login flow collects label, origin, identifier_type (default email), identifier, password (hidden), optional otp_secret
- Secret payload includes identifier_type, identifier, password, optional otp_secret
- identifier_type/identifier stored as metadata, not encrypted payload
- add_item called with kind="login", label, secret, origin
- Payment/address branches import ADDRESS_FIELDS, PAYMENT_FIELDS, REQUIRED_FIELDS from agent.vault_store
- Output truncated after approximately line 92 of vault.py; remaining grep results not visible

## Concepts
- vault CLI
- secret management
- OTP two-factor authentication
- hermes-agent
- interactive CLI
- encrypted at rest

## Files
- `~/.hermes/hermes-agent/hermes_cli/vault.py`
- `~/.hermes/hermes-agent/agent/vault_store.py`
- `~/.hermes/hermes-agent/apps/desktop/src/app/settings/index.tsx`
- `~/.hermes/hermes-agent/apps/docs/content/en/user-guide/desktop.md`
- `~/.hermes/hermes-agent/apps/docs/content/en/user-guide/security.md`

_Importance: 4 · Confidence: 1_
