---
type: CommandRun
title: VaultStore read all stored login entries
description: executed via hermes_tools terminal in agent code context
resource: agentmemory://observation/obs_mxyp8cxv_8131d2133da5
tags: ["VaultStore", "credential vault", "login entries", "hermes-tools terminal", "commandrun"]
timestamp: 2026-12-22T12:47:37.603056+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

The post_tool_call hook captured an execute_code invocation that read every entry from the local VaultStore and printed their labels and metadata. Four login credentials were discovered, but secret values were not exposed. This confirms the vault's schema and stored service labels.

## Facts
- Tool execute_code ran Python code importing VaultStore from /home/davec/.hermes/hermes-agent/agent.vault_store
- VaultStore._read_all() returned 4 entries, all kind= login
- Entry labels: auth.araglegal.com, rsync.net, Google (carltontc.com), YouTube
- Entry keys: created_at, id, identifier, identifier_type, kind, label, origin, secret
- Execution succeeded with exit_code 0, output 512 bytes, duration ~1.01s kernel time

## Concepts
- VaultStore
- credential vault
- login entries
- hermes-tools terminal

## Files
- `/home/davec/.hermes/hermes-agent/agent/vault_store.py`

_Importance: 5 · Confidence: 1_
