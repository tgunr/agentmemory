---
type: CommandRun
title: Inspected Hermes gateway state for platform connections
description: Read ~/.hermes/gateway_state.json and parsed platform statuses via terminal
resource: agentmemory://observation/obs_mx8z03aj_5bbd3f0dcd59
tags: ["gateway state", "platform connection status", "duplicate credential", "worker profiles", "Hermes gateway", "commandrun"]
timestamp: 2026-12-04T12:39:07.435523+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to inspect ~/.hermes/gateway_state.json and extract per-platform connection status. Telegram and email are connected; bluebubbles is disconnected and needs attention. A worker:telegram entry is in fatal state due to duplicate credentials across 'default' and 'worker' profiles. The command completed successfully with exit code 0.

## Facts
- Command: cat ~/.hermes/gateway_state.json | python3 -c script to print writer_pid and platforms
- Top-level writer_pid: None
- telegram platform: state=connected, updated_at=2026-12-03T18:41:25.526928+00:00, needs_attention=false, writer_pid=25990
- email platform: state=connected, updated_at=2026-12-04T11:21:53.125204+00:00, needs_attention=false, writer_pid=25990
- bluebubbles platform: state=disconnected, updated_at=2026-08-27T13:59:36.298579+00:00, needs_attention=true, retrying_since=2026-08-27T11:02:28.471518+00:00, writer_pid=7814
- worker:telegram: state=fatal, error_code=duplicate_credential, error about 'default' and 'worker' profiles sharing the same telegram credential
- Command exit_code=0, is_error=false, auto-approved via 'always' approval despite -c flag
- Task ID: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d

## Concepts
- gateway state
- platform connection status
- duplicate credential
- worker profiles
- Hermes gateway

## Files
- `~/.hermes/gateway_state.json`

_Importance: 5 · Confidence: 1_
