---
type: CommandRun
title: launchctl unload of turboquant plist failed with I/O error
description: macOS LaunchAgent service cleanup attempt
resource: agentmemory://observation/obs_mtbmvi1s_57b6cd300f7d
tags: ["launchctl", "LaunchAgent", "macOS launchd", "plist unload", "I/O error 5", "commandrun"]
timestamp: 2026-08-27T14:44:07.070495+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

Attempted to unload the TurboQuant serve LaunchAgent plist via launchctl. The unload command reported an I/O error (5) but the shell exited 0 because of semicolon command chaining. Verification confirmed the plist is not currently loaded, which is the desired end state.

## Facts
- Command attempted: launchctl unload /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist
- Unload returned: "Unload failed: 5: Input/output error" suggesting use of launchctl bootout as root
- unload exit code was 0 due to semicolon chaining with echo
- launchctl list | grep -i turboquant returned empty, confirming plist is not loaded
- Fallback message printed: "tq plist not loaded (good)"

## Concepts
- launchctl
- LaunchAgent
- macOS launchd
- plist unload
- I/O error 5

## Files
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`

_Importance: 5 · Confidence: 1_
