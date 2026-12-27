---
type: CommandRun
title: Checked codesign and TCC permissions for Categorize Panel Voice app
description: Terminal command to inspect app code signature and existing TCC access entries
resource: agentmemory://observation/obs_mwzfaitv_e61cb0966176
tags: ["codesign", "TCC permissions", "macOS", "cdhash", "commandrun"]
timestamp: 2026-11-27T20:17:26.227825+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

Ran codesign -dr - to inspect the code signature of Categorize Panel Voice.app and queried the TCC.db for existing microphone/speech recognition permissions. The app has a valid code signature with cdhash 1bff799d392c4b8c83cf4a41465b4c44d05bdabf, and no prior TCC access entries exist for this client. This information is needed before inserting TCC permissions.

## Facts
- App path: /Users/davec/Applications/Categorize Panel Voice.app
- Executable: /Users/davec/Applications/Categorize Panel Voice.app/Contents/MacOS/CategorizePanel
- Code signature cdhash: 1bff799d392c4b8c83cf4a41465b4c44d05bdabf
- No existing TCC entries found for client matching categorize
- Command exit code: 0, status: ok
- Tool call ID: toolu_vrtx_015TTJXJJVveSboUusLqZpg8

## Concepts
- codesign
- TCC permissions
- macOS
- cdhash

## Files
- `/Users/davec/Applications/Categorize Panel Voice.app`
- `/Users/davec/Library/Application Support/com.apple.TCC/TCC.db`

_Importance: 5 · Confidence: 1_
