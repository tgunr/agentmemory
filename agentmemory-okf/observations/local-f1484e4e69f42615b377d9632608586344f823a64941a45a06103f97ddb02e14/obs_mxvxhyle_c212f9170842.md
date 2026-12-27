---
type: CommandRun
title: Inspected Hermes memory dirs and LaunchAgent state
description: executed terminal commands via hermes_tools to list memory files and agentmemory launch agent
resource: agentmemory://observation/obs_mxvxhyle_c212f9170842
tags: ["Hermes memory profiles", "LaunchAgent plist", "memory compression", "commandrun"]
timestamp: 2026-12-20T14:15:43.969367+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

The agent ran terminal commands to inspect the Hermes memory profile directory and the agentmemory LaunchAgent configuration. It discovered two memory files in the develop profile, a large agentmemory index on an external volume, and a disabled LaunchAgent plist, suggesting the agentmemory background service is not currently active.

## Facts
- ~/.hermes/profiles/develop/memories/ contains MEMORY.md (4107 bytes, Dec 15) and USER.md (1361 bytes, Nov 25)
- /Volumes/AI/agentmemory/agentmemory-okf contains a graph/ directory and index.md (~2.2MB)
- ~/Library/LaunchAgents/ contains com.github.agentmemory.plist.disabled-20261219T013907, indicating the agentmemory LaunchAgent is disabled
- User is davec (staff); no active launchctl agentmemory entry was found

## Concepts
- Hermes memory profiles
- LaunchAgent plist
- memory compression

## Files
- `/Users/davec/.hermes/profiles/develop/memories/MEMORY.md`
- `/Users/davec/.hermes/profiles/develop/memories/USER.md`
- `/Volumes/AI/agentmemory/agentmemory-okf/index.md`
- `/Users/davec/Library/LaunchAgents/com.github.agentmemory.plist.disabled-20261219T013907`

_Importance: 4 · Confidence: 1_
