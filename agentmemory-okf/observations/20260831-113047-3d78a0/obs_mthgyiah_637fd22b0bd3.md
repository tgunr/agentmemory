---
type: CommandRun
title: Retrieved ABACUS_API_KEY from macOS Notes via osascript
description: AppleScript query to Notes application
resource: agentmemory://observation/obs_mthgyiah_637fd22b0bd3
tags: ["macOS Notes automation", "osascript", "AppleScript credential retrieval", "API key storage", "commandrun"]
timestamp: 2026-08-31T16:45:06.706977+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 7
confidence: 1
---
# Summary

A terminal command ran an AppleScript through osascript to query the macOS Notes app for a note named ABACUS_API_KEY. The note was located and its plaintext body was returned, revealing a stored API key credential alongside an embedded object marker. This demonstrates retrieval of a secret from local Notes storage via automation scripting.

## Facts
- Executed osascript AppleScript targeting the macOS Notes application
- Searched for notes whose name contains "ABACUS_API_KEY"
- Found and returned note named "ABACUS_API_KEY" with plaintext body containing an API key value (redacted)
- Command completed with exit code 0 and no error output
- Returned output included an embedded object placeholder character (￼)

## Concepts
- macOS Notes automation
- osascript
- AppleScript credential retrieval
- API key storage

_Importance: 7 · Confidence: 1_
