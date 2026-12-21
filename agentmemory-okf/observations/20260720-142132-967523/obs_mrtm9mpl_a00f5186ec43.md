---
type: CommandRun
title: Diagnosed running agentmemory Node process and deployment paths
description: post_tool_call hook inspected PID 63078, served HTML hashes, and launchd config
resource: agentmemory://observation/obs_mrtm9mpl_a00f5186ec43
tags: ["Node.js process inspection", "launchd LaunchAgent", "agentmemory deployment", "MD5 hash comparison", "commandrun"]
timestamp: 2026-07-20T19:27:33.173561+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 5
confidence: 1
---
# Summary

Investigated the running agentmemory Node process (PID 63078) to determine which dist it serves and how it is launched. The process runs dist/index.mjs from /Volumes/AI/agentmemory, and the served viewer HTML hash matches neither the /tmp copy nor either local dist build, suggesting stale or mismatched deployment artifacts. The launchd wrapper starts the iii engine (not cli.mjs directly) to avoid a double-worker race.

## Facts
- PID 63078 runs `node dist/index.mjs` with cwd /Volumes/AI/agentmemory
- Node binary: /opt/homebrew/Cellar/node/26.5.0/bin/node
- MD5 /tmp/live-viewer.html = 45992f9b5011a53a0bba1cea26a523ed
- MD5 /Volumes/AI/agentmemory/dist/viewer/index.html = b6218625c3dc725dc21f11a32c41036b
- MD5 /Volumes/davec/agentmemory/dist/viewer/index.html = b5482733ba62d38814c54e644ce15e47
- All three viewer HTML hashes differ, indicating served content does not match either local build
- LaunchAgent plists exist: com.github.agentmemory.plist and .bak in ~/Library/LaunchAgents
- Wrapper ~/.agentmemory/launchd-wrapper.sh runs iii engine with config /Volumes/AI/agentmemory/iii-config.yaml
- Environment: AGENTMEMORY_DATA_DIR=/Users/davec/data/agentmemory, REDIS_URL=redis://localhost:6379

## Concepts
- Node.js process inspection
- launchd LaunchAgent
- agentmemory deployment
- MD5 hash comparison

## Files
- `/Volumes/AI/agentmemory/dist/viewer/index.html`
- `/Volumes/davec/agentmemory/dist/viewer/index.html`
- `/tmp/live-viewer.html`
- `/Users/davec/Library/LaunchAgents/com.github.agentmemory.plist`
- `/Users/davec/.agentmemory/launchd-wrapper.sh`
- `/Volumes/AI/agentmemory/iii-config.yaml`

_Importance: 5 · Confidence: 1_
