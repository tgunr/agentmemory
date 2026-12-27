---
type: CommandRun
title: Checked TCC logs for categorize-panel-voice authorization requests
description: Ran log show to inspect tccd access events for the Categorize Panel Voice app
resource: agentmemory://observation/obs_mwzfbbsb_de3f554475e3
tags: ["macOS TCC (Transparency, Consent, and Control)", "tccd authorization logs", "log show command", "静态代码身份验证", "commandrun"]
timestamp: 2026-11-27T20:18:03.755395+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to query macOS TCC (Transparency, Consent, and Control) logs for authorization events related to the Categorize Panel Voice app. The logs confirm tccd processed access requests from the app (PID 5027) and verified its static code identity at the bundle path, indicating the app is triggering TCC authorization checks.

## Facts
- Command: log show --predicate 'process == "tccd" AND message CONTAINS "categorize-panel-voice"' --last 1m
- Exit code: 0, no error, duration 2032ms
- App identifier: com.davec.categorize-panel-voice
- App binary path: /Users/davec/Applications/Categorize Panel Voice.app/Contents/MacOS/CategorizePanel
- Accessing process PID 5027, auid/euid 501; requesting tccd PID 181, auid/euid 0
- Two TCC access events logged: msgID 315.52599 and 315.52600 with AUTHREQ_ATTRIBUTION and AUTHREQ_SUBJECT
- Static code identity verified for identifier com.davec.categorize-panel-voice at the app bundle path

## Concepts
- macOS TCC (Transparency, Consent, and Control)
- tccd authorization logs
- log show command
- 静态代码身份验证

## Files
- `/Users/davec/Applications/Categorize Panel Voice.app/Contents/MacOS/CategorizePanel`

_Importance: 3 · Confidence: 1_
