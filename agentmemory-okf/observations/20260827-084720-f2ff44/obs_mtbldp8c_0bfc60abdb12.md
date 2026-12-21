---
type: CommandRun
title: Memory add failed: BlueBubbles removal entry exceeds 4,096 char limit
description: post_tool_call hook on memory tool; current usage 3,658/4,096 chars
resource: agentmemory://observation/obs_mtbldp8c_0bfc60abdb12
tags: ["memory limit management", "BlueBubbles iMessage integration removal", "Hermes config.yaml and .env cleanup", "gateway restart via launchctl", "commandrun"]
timestamp: 2026-08-27T14:02:16.951962+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

The memory tool rejected an add operation because it would push memory over its 4,096 character limit (3,658 currently used). The rejected entry documented the permanent removal of BlueBubbles/iMessage from Hermes, emphasizing that env var cleanup plus config removal and a gateway restart are required, since disabling in config alone leaves a reconnect watcher running.

## Facts
- Attempted memory add action was rejected: projected 4,403/4,096 chars, over the limit.
- BlueBubbles (iMessage) integration is permanently removed from Hermes; must strip BLUEBUBBLES_* env vars from ALL .env files (main + every profile) and remove bluebubbles: block from each config.yaml.
- enabled: false in config.yaml is insufficient — the adapter reads BLUEBUBBLES_SERVER_URL from .env and spawns a reconnect watcher logging every 60-300s.
- Gateway restart required after env removal: launchctl kickstart -k gui/$UID/ai.hermes.gateway.
- config.yaml patch via patch tool is blocked; use hermes config unset platforms.bluebubbles for main config.

## Concepts
- memory limit management
- BlueBubbles iMessage integration removal
- Hermes config.yaml and .env cleanup
- gateway restart via launchctl

## Files
- `config.yaml`
- `.env`

_Importance: 5 · Confidence: 1_
