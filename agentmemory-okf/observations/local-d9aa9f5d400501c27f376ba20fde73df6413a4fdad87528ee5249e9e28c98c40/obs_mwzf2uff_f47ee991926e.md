---
type: Error
title: Terminal command rejected for using backgrounding operator
description: post_tool_call hook output
resource: agentmemory://observation/obs_mwzf2uff_f47ee991926e
tags: ["terminal backgrounding", "macOS TCC permissions", "microphone access", "speech recognition authorization", "error"]
timestamp: 2026-11-27T20:11:28.011053+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 3
confidence: 1
---
# Summary

A terminal command was rejected because it used the '&' backgrounding operator in a foreground terminal call. The system requires background jobs to be submitted with background=true and optionally notify_on_complete=true. The command was attempting to inspect macOS TCC permissions for microphone and speech recognition, then run categorize-panel-voice, but no output was produced due to the rejection.

## Facts
- Tool: terminal, duration: 457ms, status: error
- Command used '&' backgrounding operator ($HOME/Applications/categorize-panel-voice 2>&1 &)
- Error message instructs to re-send WITHOUT '&' using terminal(command="<cmd>", background=true)
- Suggested add notify_on_complete=true for bounded jobs
- Task ID: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
- Tool call ID: toolu_vrtx_01G5UQSy68PWt8wZKyTwVzmV
- Turn ID: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40:local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40:8639dcf1
- Original command attempted to kill categorize-panel-voice, check TCC microphone/speech permissions via sqlite3, and run the binary with stderr visible
- Referenced paths: ~/Library/Application Support/com.apple.TCC/TCC.db, $HOME/Applications/categorize-panel-voice

## Concepts
- terminal backgrounding
- macOS TCC permissions
- microphone access
- speech recognition authorization

## Files
- `~/Library/Application Support/com.apple.TCC/TCC.db`
- `$HOME/Applications/categorize-panel-voice`

_Importance: 3 · Confidence: 1_
