---
type: CommandRun
title: Inspected Hermes connections via SSH on pro.local
description: Ran Python script to list connection IDs and keys from connections.json
resource: agentmemory://observation/obs_mvuhb4ky_b1a35050065e
tags: ["Hermes connections", "JSON configuration inspection", "SSH remote command execution", "credential redaction", "commandrun"]
timestamp: 2026-10-30T04:35:20.430076+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 5
confidence: 1
---
# Summary

An SSH command to pro.local ran a Python script that parsed the Hermes connections.json file and printed each connection's ID and keys, redacting sensitive fields like tokens. The output reveals three configured connections—local, mini, and pve—with mini and pve containing host, token, and user fields, indicating remote connection configurations.

## Facts
- Connected to pro.local via SSH and executed Python to read ~/Library/Application Support/Hermes/connections.json
- Three connections found: local, mini, pve
- local connection keys: id, kind, label
- mini connection keys: host, id, kind, label, token, user; token redacted
- pve connection keys: host, id, kind, label, token, user; token redacted
- Command exited with code 0 and no error

## Concepts
- Hermes connections
- JSON configuration inspection
- SSH remote command execution
- credential redaction

## Files
- `~/Library/Application Support/Hermes/connections.json`

_Importance: 5 · Confidence: 1_
