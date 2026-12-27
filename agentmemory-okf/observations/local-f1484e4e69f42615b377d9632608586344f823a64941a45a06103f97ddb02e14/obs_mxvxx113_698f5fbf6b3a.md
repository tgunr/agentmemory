---
type: discovery
title: Agentmemory secrets consistent across mini and remote; compose worker config inspected
description: Compared AGENTMEMORY_SECRET hashes between local mini and remote host 10.1.2.1
resource: agentmemory://observation/obs_mxvxx113_698f5fbf6b3a
tags: ["agentmemory", "iii compose worker", "secret verification", "file-based state store", "discovery"]
timestamp: 2026-12-20T14:27:26.966777+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

Verified that the AGENTMEMORY_SECRET is identical across the local mini environment (three .env files) and the remote host 10.1.2.1, ruling out a secret mismatch. Inspected the remote iii compose worker configuration, which runs in namespace agentmemory-3111 against a local engine on port 49134 with file-based state storage. No iii or agentmemory systemd units are registered on the remote, suggesting the worker is launched via compose rather than systemd.

## Facts
- AGENTMEMORY_SECRET hash matches across all checked locations: 059293d6598cb7f48b9e0e02c688835076a6c4c4849c0a5bdc02a13cb878e28d
- Secret checked in ~/.agentmemory/.env, ~/.hermes/.env, and ~/.hermes/profiles/develop/.env on mini, plus /home/davec/.agentmemory/.env on remote 10.1.2.1
- No systemd services matching "iii" or "agentmem" found on remote (neither user nor system scope)
- Remote compose worker config at /home/davec/data/agentmemory/compose/worker-compose.yaml uses namespace agentmemory-3111 and iii engine at ws://127.0.0.1:49134
- State worker uses file-based kv store at /home/davec/data/agentmemory/state_store.db with save_interval_ms 2000

## Concepts
- agentmemory
- iii compose worker
- secret verification
- file-based state store

## Files
- `/home/davec/data/agentmemory/compose/worker-compose.yaml`
- `~/.agentmemory/.env`
- `~/.hermes/.env`
- `~/.hermes/profiles/develop/.env`

_Importance: 5 · Confidence: 1_
