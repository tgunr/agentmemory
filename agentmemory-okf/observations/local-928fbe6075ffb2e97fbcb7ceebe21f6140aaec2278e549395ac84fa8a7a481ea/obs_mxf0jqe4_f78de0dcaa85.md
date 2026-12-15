---
type: Error
title: Terminal Command Timeout
description: Attempt to locate web browsers on macOS failed due to timeout
resource: agentmemory://observation/obs_mxf0jqe4_f78de0dcaa85
tags: ["shell command timeout", "macOS application paths", "browser discovery", "error"]
timestamp: 2026-12-08T18:09:00.508432+00:00
source: agentmemory
session_id: local-928fbe6075ffb2e97fbcb7ceebe21f6140aaec2278e549395ac84fa8a7a481ea
importance: 3
confidence: 1
---
# Summary

The agent attempted to identify installed web browsers on the system to proceed with a task. The terminal execution exceeded the maximum allowed duration of 420 seconds, resulting in a timeout error without providing output.

## Facts
- Command attempted to list installed browsers in /Applications and search Application Support directories
- The 'terminal' tool timed out after 420 seconds
- The command used grep and expansion for Chrome, Brave, Edge, Chromium, Safari, and Firefox

## Concepts
- shell command timeout
- macOS application paths
- browser discovery

_Importance: 3 · Confidence: 1_
