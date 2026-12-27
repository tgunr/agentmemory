---
type: CommandRun
title: macOS TCC log query for voice panel permission
description: post_tool_call hook, terminal tool
resource: agentmemory://observation/obs_mwzfbmye_e0dcf7c39f20
tags: ["macOS TCC", "tccd daemon", "Voice permission", "LSUIElement", "commandrun"]
timestamp: 2026-11-27T20:18:18.230676+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 4
confidence: 1
---
# Summary

The agent executed a macOS log show command against the tccd daemon to diagnose why a categorize-panel-voice permission prompt was not appearing, with inline notes that authValue=2 indicates denial and authReason=4 indicates user denial or never asked. The query returned no results and exited cleanly, suggesting no recent TCC categorization events for that service. This is relevant because LSUIElement applications may suppress UI permission dialogs, requiring log-based diagnosis.

## Facts
- Ran terminal command querying tccd process logs for categorize-panel-voice service requests over the last 1 minute
- Inline comments note authValue=2 means denied and authReason=4 means user denied or never asked
- Command output was empty with exit code 0 and no error, indicating no matching TCC log entries
- Investigation motivated by LSUIElement apps potentially not showing permission prompts

## Concepts
- macOS TCC
- tccd daemon
- Voice permission
- LSUIElement

_Importance: 4 · Confidence: 1_
