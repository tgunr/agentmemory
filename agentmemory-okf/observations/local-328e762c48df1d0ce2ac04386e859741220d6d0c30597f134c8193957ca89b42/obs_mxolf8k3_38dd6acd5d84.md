---
type: CommandRun
title: Remove legacy Google Software Update
description: Cleaning up deprecated Google updater files and verifying modern updater status
resource: agentmemory://observation/obs_mxolf8k3_38dd6acd5d84
tags: ["system cleanup", "Google Software Update", "GoogleUpdater", "Keystone", "launchd", "commandrun"]
timestamp: 2026-12-15T11:03:18.291404+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 5
confidence: 1
---
# Summary

The command successfully removed legacy Google Software Update files from both system and user directories. It verified that the modern GoogleUpdater mechanism is unaffected and that no residual Keystone files remain in launchd folders.

## Facts
- Deleted legacy GoogleSoftwareUpdate directories from /Library/Google/ and ~/Library/Google/
- Confirmed removal of legacy directories via ls -ld
- Verified modern GoogleUpdater remains intact at ~/Library/Application Support/Google/GoogleUpdater
- Confirmed com.google.GoogleUpdater.wake.plist is still present in ~/Library/LaunchAgents/
- No 'keystone' related files were found in launchd directories

## Concepts
- system cleanup
- Google Software Update
- GoogleUpdater
- Keystone
- launchd

## Files
- `/Library/Google/GoogleSoftwareUpdate`
- `~/Library/Google/GoogleSoftwareUpdate`
- `~/Library/Application Support/Google/GoogleUpdater`
- `~/Library/LaunchAgents/com.google.GoogleUpdater.wake.plist`

_Importance: 5 · Confidence: 1_
