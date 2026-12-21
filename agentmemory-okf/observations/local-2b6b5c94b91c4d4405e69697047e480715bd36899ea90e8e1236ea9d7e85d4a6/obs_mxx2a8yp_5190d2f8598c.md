---
type: CommandRun
title: Agent Memory infrastructure status check
description: Cron task verifying AM worker, port 3111, and launchctl registration
resource: agentmemory://observation/obs_mxx2a8yp_5190d2f8598c
tags: ["Agent Memory", "AM worker", "launchd", "launchctl", "SSH tunnel", "port 3111", "commandrun"]
timestamp: 2026-12-21T09:17:28.417705+00:00
source: agentmemory
session_id: local-2b6b5c94b91c4d4405e69697047e480715bd36899ea90e8e1236ea9d7e85d4a6
importance: 5
confidence: 1
---
# Summary

A terminal status check was executed as part of a cron task to verify Agent Memory infrastructure health. The AM worker process is not running, but port 3111 is occupied by an SSH tunnel process and agentmemory-tunnel is registered in launchctl. The nightly log and wrapper/index scripts all exist with expected permissions.

## Facts
- AM worker process (dist/index.mjs) is NOT running
- Port 3111 is listening via ssh process PID 12326 on 127.0.0.1
- com.davec.agentmemory-tunnel is registered in launchctl list
- /Users/davec/.agentmemory/launchd-wrapper.sh exists (1017 bytes, executable)
- /Users/davec/.hermes/scripts/nightly_okf_index.sh exists (1094 bytes, executable)
- /Users/davec/data/consolidated-okf/nightly.log exists (173035 bytes)

## Concepts
- Agent Memory
- AM worker
- launchd
- launchctl
- SSH tunnel
- port 3111

## Files
- `/Users/davec/.agentmemory/launchd-wrapper.sh`
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`
- `/Users/davec/data/consolidated-okf/nightly.log`

_Importance: 5 · Confidence: 1_
