---
type: FileRead
title: Read tail of settings.toml showing model and agent config
description: /Users/davec/.openwarp/settings.toml lines 5100-5228
resource: agentmemory://observation/obs_muciq6bp_d054db1d1828
tags: ["TOML configuration", "AI model registry", "Ollama Cloud", "Warp terminal settings", "agent configuration", "fileread"]
timestamp: 2026-09-22T10:15:28.641143+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 2
confidence: 1
---
# Summary

Read the final ~130 lines of settings.toml, capturing the end of the Ollama Cloud model registry plus the agents, general, updates, and warpify configuration sections. No changes were made; this was a read-only inspection of Warp terminal settings.

## Facts
- File path: /Users/davec/.openwarp/settings.toml; total_lines: 5228; file_size: 137153 bytes
- Read offset 5100 with limit 130; not truncated
- Ollama Cloud provider list ends at line 5203 with models: deepseek-v4-flash:0731, deepseek-v4-pro:0813, deepseek-v4.1-flash, glm-5.2, glm-5.3, glm-5.3-flash, kimi-k2.7-code, kimi-k3, minimax-m3, nemotron-3-ultra
- Model fields include id, name, context_window, max_output_tokens, and boolean flags audio, image, pdf, reasoning
- [agents.warp_agent.input]: nld_in_terminal_enabled = true, ai_auto_detection_enabled = false
- [agents.voice]: voice_input_toggle_key = "control_right"
- [agents.byop]: last_used_model_id = "byop::kilo-auto/balanced"
- [agents.mcp_servers]: file_based_mcp_enabled = true
- [general]: show_warning_before_quitting = false
- [updates]: automatic_updates_enabled = false
- [warpify.ssh]: use_ssh_tmux_wrapper = true

## Concepts
- TOML configuration
- AI model registry
- Ollama Cloud
- Warp terminal settings
- agent configuration

## Files
- `/Users/davec/.openwarp/settings.toml`

_Importance: 2 · Confidence: 1_
