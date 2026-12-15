---
type: FileRead
title: Read hermes_cli/main.py early launch logic
description: Examining configuration precedence and TUI/CLI decision making
resource: agentmemory://observation/obs_mtk3vv9o_ce12c79577b0
tags: ["early configuration loading", "TTY detection", "command-line precedence", "mouse-tracking suppression", "SGR/X10 mouse reports", "fileread"]
timestamp: 2026-09-02T13:02:27.080466+00:00
source: agentmemory
session_id: 20260902_080058_7236d7
importance: 6
confidence: 1
---
# Summary

The user inspected the entry point of the CLI to understand how it decides between TUI and CLI modes. This is critical for understanding how the agent handles environment-specific startup behavior and prevents terminal corruption.

## Facts
- The system uses an early configuration read mechanism (`_config_default_interface_early`) to avoid heavy imports.
- Precedence for interface selection: `--cli` flag > `--tui` flag / `HERMES_TUI` env > TTY check > `config.yaml` value.
- A TTY gate is implemented to prevent the TUI from attempting to boot in non-interactive environments (cron, pipes, etc.).
- Mouse-tracking residue suppression is handled early to prevent SGR/X10 mouse reports from polluting shell scrollback during Python startup.
- `_EARLY_INTERFACE_CACHE` is used to cache the YAML-based config read.

## Concepts
- early configuration loading
- TTY detection
- command-line precedence
- mouse-tracking suppression
- SGR/X10 mouse reports

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main.py`

_Importance: 6 · Confidence: 1_
