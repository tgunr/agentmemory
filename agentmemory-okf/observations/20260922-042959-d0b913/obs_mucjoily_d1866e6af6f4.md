---
type: FileRead
title: Read .openwarp/settings.toml lines 5140-5228
description: Configuration file read showing Ollama Cloud models and agent settings
resource: agentmemory://observation/obs_mucjoily_d1866e6af6f4
tags: ["TOML configuration", "Warp terminal settings", "Ollama Cloud models", "agent configuration", "MCP servers", "BYOP", "SSH tmux wrapper", "fileread"]
timestamp: 2026-09-22T10:42:10.865925+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

Read the tail end of /Users/davec/.openwarp/settings.toml, capturing the closing Ollama Cloud model array and several agent/general/update/warpify configuration sections. No changes were made; this is a read-only observation of Warp/OpenWarp client settings.

## Facts
- File path: /Users/davec/.openwarp/settings.toml
- Total lines: 5228; file size: 137153 bytes; truncated: false
- Ollama Cloud provider models listed: glm-5.3, glm-5.3-flash, kimi-k2.7-code, kimi-k3, minimax-m3, nemotron-3-ultra with audio/image/pdf/reasoning flags and context/output token limits
- [agents.warp_agent.input]: nld_in_terminal_enabled = true, ai_auto_detection_enabled = false
- [agents.voice]: voice_input_toggle_key = "control_right"
- [agents.byop]: last_used_model_id = "byop::kilo-auto/balanced"
- [agents.mcp_servers]: file_based_mcp_enabled = true
- [general]: show_warning_before_quitting = false
- [updates]: automatic_updates_enabled = false
- [warpify.ssh]: use_ssh_tmux_wrapper = true

## Concepts
- TOML configuration
- Warp terminal settings
- Ollama Cloud models
- agent configuration
- MCP servers
- BYOP
- SSH tmux wrapper

## Files
- `/Users/davec/.openwarp/settings.toml`

_Importance: 3 · Confidence: 1_
