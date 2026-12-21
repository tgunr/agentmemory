---
type: CommandRun
title: Time Machine logs show volume capability access denied
description: Checked recent com.apple.TimeMachine logs for backup failure indicators
resource: agentmemory://observation/obs_mwz7wowk_7e4a753ff87f
tags: ["macOS Time Machine logs", "log show predicate", "Operation not permitted", "volume mount permissions", "backup diagnostics", "commandrun"]
timestamp: 2026-11-27T16:50:43.604354+00:00
source: agentmemory
session_id: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c
importance: 4
confidence: 1
---
# Summary

A Time Machine log check surfaced repeated Operation not permitted failures when SystemUIServer attempted to read capabilities for multiple mounted volumes. This points toward a volume access or permission issue, though the output was truncated and no clear disk-full or deletion event was visible in the excerpt.

## Facts
- Ran log show with predicate subsystem == "com.apple.TimeMachine" for the last 2h in compact style, then grepped for full, space, error, fail, purg, thin, and delet, and tailed 30 lines.
- Repeated errors came from SystemUIServer[774] under com.apple.TimeMachine:General: "Failed to read capabilities for '/Volumes/ai', error: Operation not permitted".
- Same Operation not permitted errors appeared for /Volumes/davec, /Volumes/alpha, /Volumes/beta, /Volumes/3cl, /Volumes/www, /Volumes/mcp, /Volumes/zips, /Volumes/design, and /Volumes/projects.
- Errors were repeated around 2026-11-27 10:48:07, 10:49:12, and 10:50:16, with the output truncated after later entries.
- The shown excerpt contains repeated volume capability access failures and no visible full-space or deletion lines before truncation.

## Concepts
- macOS Time Machine logs
- log show predicate
- Operation not permitted
- volume mount permissions
- backup diagnostics

_Importance: 4 · Confidence: 1_
