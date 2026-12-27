---
type: CommandRun
title: macOS TCC permission check returned empty results
description: Diagnosing denied auth for app with "categorize" in name via tccd logs and TCC.db
resource: agentmemory://observation/obs_mwzf9sn1_f78c9a289d6c
tags: ["macOS TCC (Transparency, Consent, and Control)", "TCC.db SQLite database", "tccd daemon", "auth_value=2 DENIED", "microphone/speech permissions", "commandrun"]
timestamp: 2026-11-27T20:16:52.285301+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

An investigator ran a terminal command to determine why a service was denied (authValue=2) for an app containing "categorize". The command checked recent tccd log messages and queried the macOS TCC.db SQLite database directly, but returned no results and exited with code 1, indicating no matching permission records were found.

## Facts
- Command queried tccd logs and SQLite TCC.db for client matching "categorize" or "davec.categorize"
- TCC.db path: /Users/davec/Library/Application Support/com.apple.TCC/TCC.db
- Looking for auth_value=2 (DENIED) entries for speech/microphone/categorize services
- Command output was empty, exit code 1, status error, duration 3111ms
- No matching TCC access records or tccd log messages found in the queried time windows

## Concepts
- macOS TCC (Transparency, Consent, and Control)
- TCC.db SQLite database
- tccd daemon
- auth_value=2 DENIED
- microphone/speech permissions

## Files
- `/Users/davec/Library/Application Support/com.apple.TCC/TCC.db`

_Importance: 5 · Confidence: 1_
