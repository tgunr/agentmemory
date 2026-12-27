---
type: CommandRun
title: Inspect VaultStore secret entries via terminal
description: Python code execution listing vault labels and secret keys
resource: agentmemory://observation/obs_mxyp91hw_cf6c86976eb0
tags: ["VaultStore", "secret management", "credential enumeration", "_read_all", "commandrun"]
timestamp: 2026-12-22T12:48:09.428182+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

A code execution inspected the local VaultStore to enumerate stored credentials. It listed four service entries, each containing a 'password' secret key, without revealing actual password values. This confirms the vault structure and which services store passwords.

## Facts
- Tool: execute_code via hermes_tools.terminal with 60s timeout
- Script imported agent.vault_store.VaultStore from /home/davec/.hermes/hermes-agent
- Iterated VaultStore._read_all() printing each label and sorted secret keys
- Vault entries: auth.araglegal.com, rsync.net, Google (carltontc.com), YouTube
- Each entry contains secret key 'password'; actual values not printed
- Exit code 0, output 172 bytes, duration 0.82s

## Concepts
- VaultStore
- secret management
- credential enumeration
- _read_all

## Files
- `/home/davec/.hermes/hermes-agent/agent/vault_store.py`

_Importance: 5 · Confidence: 1_
