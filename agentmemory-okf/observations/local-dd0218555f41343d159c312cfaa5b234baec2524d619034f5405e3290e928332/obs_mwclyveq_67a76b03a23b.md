---
type: CommandRun
title: Inspected BetterTouchTool plist config for audio devices and secrets
description: Ran plutil and grep on BTT Application Support directory
resource: agentmemory://observation/obs_mwclyveq_67a76b03a23b
tags: ["BetterTouchTool", "plist configuration", "BTT user variables", "commandrun"]
timestamp: 2026-11-11T21:05:37.850086+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 2
confidence: 1
---
# Summary

The user inspected BetterTouchTool configuration files to check current audio devices and search for embedded credentials or "kilo" references. The plist shows input device JOUNIVO JV601 and output via AirPlay; both secret-pattern and kilo greps returned empty, indicating no exposed keys or kilo-related config in the scanned files.

## Facts
- BTTCurrentAudioInputDevice is "JOUNIVO JV601"
- BTTCurrentAudioOutputDevice is "AirPlay"
- No matches found for apiKey/api_key/Authorization/Bearer patterns in btt_data_store files
- No "kilo" references found in com.hegenberg.BetterTouchTool.plist preferences
- Command ran with exit code 0 from /Users/davec/Library/Application Support/BetterTouchTool

## Concepts
- BetterTouchTool
- plist configuration
- BTT user variables

## Files
- `/Users/davec/Library/Application Support/BetterTouchTool/btt_user_variables.plist`
- `/Users/davec/Library/Application Support/BetterTouchTool/btt_data_store.version_6_954_build_2026101902*`
- `/Users/davec/Library/Preferences/com.hegenberg.BetterTouchTool.plist`

_Importance: 2 · Confidence: 1_
