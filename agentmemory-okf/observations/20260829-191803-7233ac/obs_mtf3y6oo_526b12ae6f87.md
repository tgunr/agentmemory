---
type: Observation
title: Hermes config memory updated: profile detection and BlueBubbles removal
description: memory write - 2 replace operations applied
resource: agentmemory://observation/obs_mtf3y6oo_526b12ae6f87
tags: ["Hermes MCP profile configuration", "apply_classify.py server toggle bug", "BlueBubbles iMessage integration removal", "MCP panel reload via /reload-mcp now", "observation"]
timestamp: 2026-08-30T01:05:24.308613+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 6
confidence: 1
---
# Summary

Two memory replace operations updated Hermes configuration knowledge: corrected active profile detection (lit house/DEFAULT, not develop/ai) and documented a classify skill bug where servers without explicit enabled: keys default ON and are skipped during toggles. Also documented permanent BlueBubbles removal requiring env stripping, config block removal, and gateway restart since enabled:false alone does not stop the reconnect watcher.

## Facts
- Desktop MCP panel reflects profiles/<active>/config.yaml (active = lit house), DEFAULT profile, not develop/ai
- Bug: classify skill apply_classify.py only flips enabled: for servers with explicit key; servers lacking it (canva, desktop-commander in default) default ON and are silently skipped
- Fix: explicitly WRITE enabled: false for every server not in keep-set; reload via /reload-mcp now in chat (NOT hermes mcp reload)
- BlueBubbles (iMessage) integration permanently REMOVED from Hermes; strip BLUEBUBBLES_* env from all .env + remove bluebubbles: block from each config.yaml
- enabled:false is NOT enough — adapter reads BLUEBUBBLES_SERVER_URL and spawns reconnect watcher; gateway restart (launchctl kickstart -k gui/$UID/ai.hermes.gateway) required

## Concepts
- Hermes MCP profile configuration
- apply_classify.py server toggle bug
- BlueBubbles iMessage integration removal
- MCP panel reload via /reload-mcp now

## Files
- `memory`

_Importance: 6 · Confidence: 1_
