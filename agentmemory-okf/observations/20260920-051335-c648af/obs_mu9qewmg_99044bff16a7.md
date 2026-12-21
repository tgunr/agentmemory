---
type: CommandRun
title: SSH inspect Hermes config on pve.local
description: Remote grep of ~/.hermes/config.yaml for display, status_bar, and provider_usage
resource: agentmemory://observation/obs_mu9qewmg_99044bff16a7
tags: ["Hermes agent configuration", "SSH remote inspection", "YAML config", "TUI status bar", "provider usage", "commandrun"]
timestamp: 2026-09-20T11:27:21.253086+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 3
confidence: 1
---
# Summary

A post-tool-call SSH command connected to pve.local to inspect the Hermes agent configuration. The display section was successfully retrieved, showing 21 configuration keys including compact mode disabled, concise personality, CLI interface, and streaming enabled. Greps for status_bar configuration and provider_usage references both returned empty, indicating those sections do not currently exist in the config or TUI source.

## Facts
- SSH to pve.local succeeded with ConnectTimeout=5 and BatchMode=yes, exit code 0
- Hermes display config retrieved: compact:false, personality:concise, interface:cli, streaming:true, timestamps:false, persistent_output:true, resume_display:full, busy_input_mode:interrupt, and 13 more settings
- status_bar fields grep returned empty — no status_bar section found in ~/.hermes/config.yaml
- provider_usage reference search in ~/.hermes/hermes-agent/ui-tui/src/ returned empty — no matches found
- Workdir was /Users/davec/.hermes; command targeted remote pve.local

## Concepts
- Hermes agent configuration
- SSH remote inspection
- YAML config
- TUI status bar
- provider usage

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/hermes-agent/ui-tui/src/`

_Importance: 3 · Confidence: 1_
