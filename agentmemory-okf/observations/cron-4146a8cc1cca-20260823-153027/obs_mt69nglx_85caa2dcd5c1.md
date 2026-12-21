---
type: Error
title: Apple Mail account listing timed out via AppleScript
description: mcp__apple_mcp__mail accounts operation failed with AppleEvent timeout (-1712)
resource: agentmemory://observation/obs_mt69nglx_85caa2dcd5c1
tags: ["AppleScript automation", "osascript", "AppleEvent timeout -1712", "Mail.app MCP integration", "macOS automation permissions", "error"]
timestamp: 2026-08-23T20:35:06.064269+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260823_153027
importance: 4
confidence: 1
---
# Summary

The Mail MCP server attempted to enumerate available mail accounts by running an osascript AppleScript that loops over the accounts collection in Mail.app. The AppleEvent never returned and timed out with error -1712, so no account data was obtained. This suggests Mail.app was unresponsive, not launched, or blocked on a modal/permission prompt, which will block any Mail-dependent workflows until resolved.

## Facts
- Tool: mcp__apple_mcp__mail, operation "accounts"
- Implementation uses osascript to run AppleScript against tell application "Mail" to iterate accounts and collect their names
- Failure: "Mail got an error: AppleEvent timed out. (-1712)" at line 53:135 of the script
- No account names were returned
- Timing: hook post_tool_call at 2026-08-23T20:35:06Z

## Concepts
- AppleScript automation
- osascript
- AppleEvent timeout -1712
- Mail.app MCP integration
- macOS automation permissions

_Importance: 4 · Confidence: 1_
