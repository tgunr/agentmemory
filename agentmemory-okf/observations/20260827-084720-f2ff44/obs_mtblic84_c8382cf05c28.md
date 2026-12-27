---
type: Observation
title: Memory updated: BlueBubbles integration removed, MCP Router note retired
description: Post-tool call memory operation with remove and add actions
resource: agentmemory://observation/obs_mtblic84_c8382cf05c28
tags: ["memory compression", "BlueBubbles integration removal", "environment variable stripping", "Hermes config.yaml", "launchctl gateway restart", "observation"]
timestamp: 2026-08-27T14:05:53.378422+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

The memory engine applied two operations: removing the retired MCP Router notice and adding documentation about permanently removing BlueBubbles integration from Hermes. The update warns that simply setting enabled:false is insufficient because the adapter reads BLUEBUBBLES_SERVER_URL from .env and spawns a reconnecting watcher every 60-300s, requiring a gateway restart to kill it.

## Facts
- Removed MCP Router retirement notice from memory
- Added BlueBubbles (iMessage) integration removal documentation
- BLUEBUBBLES_* env vars stripped from all .env files
- `bluebubbles:` block removed from each config.yaml
- Config `enabled:false` is insufficient — adapter reads BLUEBUBBLES_SERVER_URL from .env and ignores enabled flag
- Gateway restart required via `launchctl kickstart -k gui/$UID/ai.hermes.gateway` after env strip
- Memory usage at 99% (4,079/4,096 chars), entry count 10

## Concepts
- memory compression
- BlueBubbles integration removal
- environment variable stripping
- Hermes config.yaml
- launchctl gateway restart

## Files
- `.env`
- `config.yaml`

_Importance: 5 · Confidence: 1_
