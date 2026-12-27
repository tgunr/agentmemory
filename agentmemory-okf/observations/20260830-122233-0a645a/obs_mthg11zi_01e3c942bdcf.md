---
type: Observation
title: BlueBubbles removed from Hermes memory
description: Memory entry replaced with permanent removal procedure
resource: agentmemory://observation/obs_mthg11zi_01e3c942bdcf
tags: ["BlueBubbles iMessage integration removal", "Hermes gateway restart", "environment variable cleanup", "observation"]
timestamp: 2026-08-31T16:19:05.930025+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

The agent updated its memory to document that BlueBubbles was permanently removed from Hermes. The entry notes that disabling via enabled:false is not enough because the adapter reads BLUEBUBBLES_SERVER_URL and spawns a reconnect watcher; full removal requires stripping environment variables, removing the config block, unsetting the platform, and restarting the gateway.

## Facts
- BlueBubbles (iMessage) integration permanently removed from Hermes
- Fix: strip BLUEBUBBLES_* env vars from all .env files
- Remove bluebubbles block from each config.yaml
- Run hermes config unset platforms.bluebubbles
- Restart gateway via launchctl kickstart -k gui/$UID/ai.hermes.gateway
- enabled:false is insufficient; adapter reads BLUEBUBBLES_SERVER_URL and spawns reconnect watcher
- Memory entry replaced successfully; usage 88% (3,643/4,096 chars), 11 entries

## Concepts
- BlueBubbles iMessage integration removal
- Hermes gateway restart
- environment variable cleanup

_Importance: 5 · Confidence: 1_
