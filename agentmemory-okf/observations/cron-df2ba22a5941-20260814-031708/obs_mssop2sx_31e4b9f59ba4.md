---
type: file_edit
title: Update AgentMemory integration skill documentation
description: Documenting AM REST worker startup, relocation breakage, and troubleshooting
resource: agentmemory://observation/obs_mssop2sx_31e4b9f59ba4
tags: ["launchd wrapper", "REST worker startup", "path relocation breakage", "agentmemory", "file_edit"]
timestamp: 2026-08-14T08:27:29.238072+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260814_031708
importance: 6
confidence: 1
---
# Summary

Updated the integration skill documentation to include critical details about the AgentMemory service architecture and a recent relocation breakage. This provides troubleshooting steps for when the REST worker fails to start due to hardcoded paths in the launchd wrapper.

## Facts
- AgentMemory (AM) REST worker runs on port 3111 via node dist/index.mjs
- Launchd agent is configured at ~/Library/LaunchAgents/com.github.agentmemory.plist
- The wrapper script is located at ~/.agentmemory/launchd-wrapper.sh
- Relocation error: AM moved from /Volumes/AI/agentmemory to /Users/davec/MCP_Local/agentmemory
- Hardcoded paths in the wrapper caused 'cd: No such file or directory' and port 3111 downtime
- Symptoms include 'Connection refused (Errno 61)' in nightly_okf_index.sh

## Concepts
- launchd wrapper
- REST worker startup
- path relocation breakage
- agentmemory

## Files
- `SKILL.md`
- `~/.agentmemory/launchd-wrapper.sh`

_Importance: 6 · Confidence: 1_
