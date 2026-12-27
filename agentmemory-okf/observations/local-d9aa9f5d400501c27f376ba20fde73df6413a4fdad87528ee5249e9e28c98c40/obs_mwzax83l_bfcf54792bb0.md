---
type: CommandRun
title: BTT trigger JSON validated successfully
description: Validated BetterTouchTool keyboard shortcut trigger for Categorize Panel via MCP
resource: agentmemory://observation/obs_mwzax83l_bfcf54792bb0
tags: ["BetterTouchTool", "BTT trigger validation", "keyboard shortcut automation", "osascript AppleScript execution", "commandrun"]
timestamp: 2026-11-27T18:15:07.329811+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 4
confidence: 1
---
# Summary

The MCP tool validated a BetterTouchTool trigger JSON configured to run a shell script invoking an AppleScript for "Categorize Panel". Validation passed with no errors or warnings, returning one informational note about action type 206 mapping. The trigger uses a keyboard shortcut with key code 122 and modifier flags 8388608.

## Facts
- Tool used: mcp__BTT__validate_btt_trigger_json
- Trigger class: BTTTriggerTypeKeyboardShortcut, key code 122, modifier keys 8388608
- Action type 206 resolves to "Run Shell Script / Execute Shell Script / Task / Terminal Command"
- Shell command: osascript "$HOME/Applications/categorize-panel.scpt"
- Validation result: valid=1, errorCount=0, warningCount=0, noteCount=1
- Duration: 50ms, status: ok

## Concepts
- BetterTouchTool
- BTT trigger validation
- keyboard shortcut automation
- osascript AppleScript execution

## Files
- `$HOME/Applications/categorize-panel.scpt`

_Importance: 4 · Confidence: 1_
