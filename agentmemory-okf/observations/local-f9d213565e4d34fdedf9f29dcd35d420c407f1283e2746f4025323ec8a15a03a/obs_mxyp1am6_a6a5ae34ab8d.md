---
type: CommandRun
title: Read vault entries via VaultStore._read_all()
description: executed python3 through hermes_tools terminal to dump sanitized vault records
resource: agentmemory://observation/obs_mxyp1am6_a6a5ae34ab8d
tags: ["VaultStore", "credential vault", "secret redaction", "_read_all", "commandrun"]
timestamp: 2026-12-22T12:42:07.998796+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

A Python snippet executed through hermes_tools read all records from a local VaultStore, stripping sensitive fields before output. Four login entries were retrieved for auth.araglegal.com, rsync.net, Google, and YouTube, demonstrating the vault reader functions without exposing credentials.

## Facts
- Tool execute_code ran python3 via hermes_tools terminal with 60s timeout
- VaultStore imported from /home/davec/.hermes/hermes-agent/agent.vault_store
- s._read_all() returned 4 login entries, printed with sensitive keys removed
- Excluded keys: password, secret, otp_secret, totp_secret, card_number, cvc
- Entry identifiers: davec@mac.com (auth.araglegal.com), fm1865b (rsync.net), davec@carltontc.com (Google, YouTube)
- Execution succeeded: exit_code 0, stdout 890 bytes, duration 0.87s kernel / 5949ms total

## Concepts
- VaultStore
- credential vault
- secret redaction
- _read_all

## Files
- `agent/vault_store.py`

_Importance: 4 · Confidence: 1_
