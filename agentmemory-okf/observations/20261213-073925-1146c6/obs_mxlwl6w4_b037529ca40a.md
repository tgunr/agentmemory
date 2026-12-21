---
type: Observation
title: Viewed launchd-service-restore skill documentation
description: skill_view tool returned skill content for restoring macOS launchd services and SMB mounts after session teardown
resource: agentmemory://observation/obs_mxlwl6w4_b037529ca40a
tags: ["launchd session teardown recovery", "macOS SMB mount restoration", "AgentMemory engine restart", "observation"]
timestamp: 2026-12-13T13:52:33.316548+00:00
source: agentmemory
session_id: 20261213_073925_1146c6
importance: 5
confidence: 1
---
# Summary

A skill_view call retrieved the launchd-service-restore skill documentation, which details how to recover macOS user launchd agents and SMB mounts after a GUI session teardown where the machine did not reboot. The document provides diagnostic steps, explains which launchctl commands work from non-GUI shells versus requiring Terminal.app, and gives exact commands to restart the AgentMemory engine and verify its health endpoints.

## Facts
- Skill name: launchd-service-restore, version 1.0.0, author: systems, license: MIT
- Tags: macos, launchd, smb, recovery, agentmemory; related skill: hermes-cron-jobs
- Symptoms: machine did not reboot but launchctl list shows zero non-com.apple.* labels; SMB mounts gone; agent logs stop at same minute
- Diagnosis: uptime + date to confirm no reboot; tail /tmp/agentmemory.stdout.log for teardown instant; launchctl list | grep -v com.apple to confirm agents gone
- Restoration: launchctl bootstrap user/501 ~/Library/LaunchAgents/homebrew.mxcl.redis.plist works for redis; agentmemory engine started directly via nohup with AGENTMEMORY_DATA_DIR and REDIS_URL env vars
- Verification: exactly one Worker registered in stdout log; /agentmemory/livez → 200; /agentmemory/health (Bearer) → 200; /agentmemory/sessions returns real data
- SMB remount only possible from Terminal.app/Finder due to keychain approval dialog; security find-internet-password fails outside GUI (exit 36)

## Concepts
- launchd session teardown recovery
- macOS SMB mount restoration
- AgentMemory engine restart

## Files
- `~/Library/LaunchAgents/homebrew.mxcl.redis.plist`
- `/tmp/agentmemory.stdout.log`
- `/tmp/agentmemory.stderr.log`
- `/Users/davec/.local/bin/iii`
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`

_Importance: 5 · Confidence: 1_
