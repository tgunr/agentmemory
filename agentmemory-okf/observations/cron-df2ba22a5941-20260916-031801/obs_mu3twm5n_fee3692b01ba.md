---
type: CommandRun
title: Inspect agentmemory and iii installations
description: Checking directory locations and configuration paths
resource: agentmemory://observation/obs_mu3twm5n_fee3692b01ba
tags: ["agentmemory installation", "environment variables", "iii binary", "launchd-wrapper", "commandrun"]
timestamp: 2026-09-16T08:18:29.286001+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260916_031801
importance: 3
confidence: 1
---
# Summary

The agent ran a diagnostic command to locate the agentmemory installation directories, the iii binary, and the paths used in the launchd-wrapper configuration. This establishes the environment layout for subsequent tasks.

## Facts
- agentmemory is installed at /Volumes/AI/agentmemory and /Users/davec/MCP_Local/agentmemory
- iii binary is located at /Users/davec/.local/bin/iii
- AGENTMEMORY_DATA_DIR is set to /Users/davec/data/agentmemory
- III_CONFIG is set to /Users/davec/MCP_Local/agentmemory/iii-config.yaml

## Concepts
- agentmemory installation
- environment variables
- iii binary
- launchd-wrapper

## Files
- `/Volumes/AI/agentmemory`
- `/Users/davec/MCP_Local/agentmemory`
- `/Users/davec/.local/bin/iii`
- `/Users/davec/.agentmemory/launchd-wrapper.sh`

_Importance: 3 · Confidence: 1_
