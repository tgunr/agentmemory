---
type: CommandRun
title: Opened macOS Microphone permissions pane via terminal
description: post_tool_call hook output
resource: agentmemory://observation/obs_mwzfnpau_6f4564fb58d8
tags: ["macOS TCC permissions", "microphone access", "System Settings deep link", "SIP protection", "commandrun"]
timestamp: 2026-11-27T20:27:41.142451+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 3
confidence: 1
---
# Summary

A terminal command was run to open the macOS System Settings Privacy & Security > Microphone pane, as part of diagnosing whether the app "Categorize Panel Voice" has microphone access. The command succeeded (exit code 0), providing a manual verification path since TCC.db is SIP-protected and direct database inspection is not feasible.

## Facts
- Terminal command executed successfully with exit code 0 and no error
- Command opened "x-apple.systempreferences:com.apple.preference.security?Privacy_Microphone" to check mic permissions
- Goal was to verify if "Categorize Panel Voice" appears in Microphone permissions
- TCC.db is SIP-protected, so system_profiler or defaults may be needed instead
- Duration was 1090 ms

## Concepts
- macOS TCC permissions
- microphone access
- System Settings deep link
- SIP protection

_Importance: 3 · Confidence: 1_
