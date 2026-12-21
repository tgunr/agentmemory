---
type: Error
title: Patch to tq_switch.sh failed — old_string not found
description: Attempted to add detect_gateway() helper for ollama-vs-default plist detection
resource: agentmemory://observation/obs_mtbcljt3_02989a9bd7be
tags: ["launchctl kickstart", "macOS LaunchAgents plist", "gateway restart", "bash function definitions", "patch failure / old_string mismatch", "Hermes gateway model profile switching", "error"]
timestamp: 2026-08-27T09:56:26.622826+00:00
source: agentmemory
session_id: 20260826_163518_0d6116
importance: 4
confidence: 1
---
# Summary

A patch to tq_switch.sh failed because the assumed adjacency of the GW variable assignment and the bounce_gateway function definition did not match the real file layout. The intended improvement was to auto-detect whether the ollama-profile gateway plist or the default one is loaded before doing a launchctl kickstart -k restart. The change still needs to be re-applied with anchors matching the actual file (GW at line 28, function defined elsewhere).

## Facts
- Target file: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
- Patch mode was "replace"; failed because old_string (GW=ai.hermes.gateway immediately followed by bounce_gateway definition) does not exist verbatim in file
- Actual file line 28: GW=ai.hermes.gateway, but the bounce_gateway function definition is not adjacent to it
- Other nearby lines: LA=/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist; OLLA_LA=.../net.polymicro.ollama.plist; MARKER=/Users/davec/.hermes/turboquant-current-model; PORT=8000
- Gateway resolves models from GLOBAL /Users/davec/.hermes/config.yaml, not profiles/<name>/ sub-config, since live ai.hermes.gateway plist has no --profile flag
- bounce_gateway is called at lines 110 and 145; script usage: tq_switch.sh {8|14|27|stop}
- Intended change: add detect_gateway() that probes launchctl list for ai.hermes.gateway-ollama then ai.hermes.gateway, falling back to ai.hermes.gateway

## Concepts
- launchctl kickstart
- macOS LaunchAgents plist
- gateway restart
- bash function definitions
- patch failure / old_string mismatch
- Hermes gateway model profile switching

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`
- `/Users/davec/Library/LaunchAgents/net.polymicro.ollama.plist`

_Importance: 4 · Confidence: 1_
