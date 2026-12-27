---
type: CommandRun
title: Checked turboquant launchd, scripts, port 8000, and memory
description: Post-tool diagnostic on macOS for the turboquant-mlx-work project
resource: agentmemory://observation/obs_mupvj8kg_88ab4b0aa77c
tags: ["launchd", "macOS LaunchAgents", "TCP port 8000", "memory pressure", "swap usage", "MLX model serving", "commandrun"]
timestamp: 2026-10-01T18:35:00.254834+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

A post-tool diagnostic inspected launchd state, LaunchAgent plists, helper scripts, port 8000, and memory. It found no active turboquant launchd job and no listener on port 8000, while the serve plist is disabled and swap usage is high. This matters for determining whether a turboquant MLX service can be started and whether system memory pressure may affect it.

## Facts
- launchctl list filtered for turboquant returned no entries, so no matching launchd job appears active.
- The only matching LaunchAgents artifact is /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist.disabled-20260827, 796 bytes, dated Aug 26 05:49, with a disabled name suffix.
- /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh exists and is executable, 6743 bytes, dated Aug 27 05:22.
- /Users/davec/MCP_Local/turboquant-mlx-work/turboquant-serve.sh exists but is not executable, 868 bytes, dated Aug 26 05:49.
- Nothing is listening on TCP port 8000.
- Memory stats show 16384-byte pages: 5640 free, 334893 active, 329890 inactive, 4224 speculative, and 0 throttled pages.
- Swap usage is total 14336.00M, used 13283.19M, free 1052.81M, and is encrypted, indicating heavy swap use.

## Concepts
- launchd
- macOS LaunchAgents
- TCP port 8000
- memory pressure
- swap usage
- MLX model serving

## Files
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist.disabled-20260827`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/turboquant-serve.sh`

_Importance: 4 · Confidence: 1_
