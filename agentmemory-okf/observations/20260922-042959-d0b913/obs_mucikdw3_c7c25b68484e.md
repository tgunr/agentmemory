---
type: FileRead
title: Read settings.toml Ollama Cloud config section
description: Lines 5180-5228 of /Users/davec/.openwarp/settings.toml
resource: agentmemory://observation/obs_mucikdw3_c7c25b68484e
tags: ["TOML configuration file", "Ollama Cloud model settings", "Warp AI agent configuration", "ファイル読み込み", "fileread"]
timestamp: 2026-09-22T10:10:58.512613+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

Read the tail end of settings.toml containing Ollama Cloud model definitions and agent/general/update/warpify configuration sections. The file defines model capabilities for minimax-m3 and nemotron-3-ultra, along with various feature flags for Warp's AI agents, voice, MCP servers, and SSH wrapper settings.

## Facts
- File path: /Users/davec/.openwarp/settings.toml
- Total lines: 5228, file size: 137153 bytes, not truncated
- Ollama Cloud models listed include minimax-m3 (context 512000, max output 131072, reasoning, image, pdf) and nemotron-3-ultra (context 262144, max output 128000, reasoning)
- Section [agents.warp_agent.input]: nld_in_terminal_enabled = true, ai_auto_detection_enabled = false
- Section [agents.voice]: voice_input_toggle_key = "control_right"
- Section [agents.byop]: last_used_model_id = "byop::kilo-auto/balanced"
- Section [agents.mcp_servers]: file_based_mcp_enabled = true
- Section [general]: show_warning_before_quitting = false
- Section [updates]: automatic_updates_enabled = false
- Section [warpify.ssh]: use_ssh_tmux_wrapper = true

## Concepts
- TOML configuration file
- Ollama Cloud model settings
- Warp AI agent configuration
- ファイル読み込み

## Files
- `/Users/davec/.openwarp/settings.toml`

_Importance: 3 · Confidence: 1_
