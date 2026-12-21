---
type: CommandRun
title: Searched macOS Voice Control commands database locations
description: Investigating where custom voice commands are stored on macOS Sequoia+
resource: agentmemory://observation/obs_mwzetxz1_64dfc56d53aa
tags: ["macOS Voice Control", "SQLite database", "Accessibility", "voicedb.sqlite", "custom commands", "commandrun"]
timestamp: 2026-11-27T20:04:32.701249+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

The agent ran a terminal investigation to locate the macOS Voice Control custom commands database on Sequoia+. It searched for SQLite files matching "CustomCommand" and inspected Accessibility and Group Containers directories. The search revealed voicedb.sqlite in ~/Library/Accessibility/ along with personalaudio and RTTTranscripts databases, indicating where voice command data may be stored.

## Facts
- Rented terminal command to find SQLite files under ~/Library containing "CustomCommand"
- Checked ~/Library/Accessibility/ and ~/Library/Group Containers/group.com.apple.accessibility*/ for voice control data
- Discovery: voicedb.sqlite exists in the Accessibility Library directory and likely contains custom command data
- Also found com.apple.personalaudio.sqlite and com.apple.RTTTranscripts.sqlite databases
- Command completed successfully with exit code 0 and no error

## Concepts
- macOS Voice Control
- SQLite database
- Accessibility
- voicedb.sqlite
- custom commands

## Files
- `~/Library/Accessibility/voicedb.sqlite`
- `~/Library/Accessibility/com.apple.personalaudio.sqlite`
- `~/Library/Accessibility/com.apple.RTTTranscripts.sqlite`

_Importance: 5 · Confidence: 1_
