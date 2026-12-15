---
type: CommandRun
title: Inspect config.yaml changes in ~/.hermes
description: Reviewing local git modifications to the Hermes configuration
resource: agentmemory://observation/obs_muoo5y4k_83c35639aa46
tags: ["configuration migration", "LLM provider switch", "TUI configuration", "git diff", "commandrun"]
timestamp: 2026-09-30T22:20:56.706966+00:00
source: agentmemory
session_id: 20260930_172045_df2bfc
importance: 5
confidence: 1
---
# Summary

The user inspected the current git state of the Hermes configuration file. The diff reveals a transition from a local Ollama-based model setup to a remote Kilocode API configuration, along with a UI preference update.

## Facts
- The file config.yaml has unstaged and staged changes.
- Added tui_statusbar: "top" to the display configuration.
- Changed model provider from ollama-launch to kilocode.
- Updated base_url to https://api.kilo.ai/api/gateway.
- Changed default model from qwen3:0.6b-128k to kilo-auto/efficient.
- Removed local ollama-specific api_key and api_mode settings.

## Concepts
- configuration migration
- LLM provider switch
- TUI configuration
- git diff

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
