---
type: CommandRun
title: Query windows sorted front-to-back via MCP run_javascript
description: Local MCP server at 127.0.0.1:64832, session 8372295C
resource: agentmemory://observation/obs_mtm1ui11_dbe029ac3ab3
tags: ["MCP server", "window enumeration", "desktop automation", "commandrun"]
timestamp: 2026-09-03T21:40:56.384441+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 2
confidence: 1
---
# Summary

A terminal curl invoked the local MCP server's run_javascript tool to enumerate on-screen windows in front-to-back order. The result lists 11 windows across Music, Mail, Hermes, Neo browser, System Settings, and Wispr Flow, with bounds, bundle IDs, PIDs, titles, and IDs. Useful as a snapshot of current desktop window state.

## Facts
- Called ai.get_windows_sorted_front_to_back() through MCP tool run_javascript
- 11 windows returned: Music (MiniPlayer, Music, Equalizer), Mail (Inbox — Google), Hermes, Neo browser (Kilo Code, Paramount+ Account, Hugging Face Qwen GGUF), System Settings (Family + untitled), Wispr Flow (Hub)
- Window bounds and PIDs included for each entry; front-to-back ordering preserved

## Concepts
- MCP server
- window enumeration
- desktop automation

_Importance: 2 · Confidence: 1_
