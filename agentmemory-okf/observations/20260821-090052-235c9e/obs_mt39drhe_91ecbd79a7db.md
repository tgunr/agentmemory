---
type: CommandRun
title: Grep config loading patterns in methods_tools.py
description: Searched for _load_cfg, load_config, and hermes_cli.config usages
resource: agentmemory://observation/obs_mt39drhe_91ecbd79a7db
tags: ["configuration loading", "hermes_cli.config", "_load_cfg", "commandrun"]
timestamp: 2026-08-21T18:04:15.071184+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 3
confidence: 1
---
# Summary

A grep command was executed to locate all configuration-loading patterns in methods_tools.py. The results show _load_cfg() is used throughout the file to retrieve config sections like quick_commands, moa, display, and goals, while load_config is imported from hermes_cli.config at line 111. This helps understand how the TUI gateway loads and accesses configuration.

## Facts
- Command: grep -n "_load_cfg\|load_config\|hermes_cli.config" /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py | head -10
- Exit code: 0
- 10 matching lines found across lines 111-1470
- Line 111-113: from hermes_cli.config import load_config as _load_config inside a method
- Lines 318, 453, 623, 683, 793, 1470: _load_cfg() called to fetch config sections
- Line 250-260: references hermes_cli.config.reload_env matching classic CLI's /reload
- Config sections accessed: quick_commands, moa, display, goals

## Concepts
- configuration loading
- hermes_cli.config
- _load_cfg

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 3 · Confidence: 1_
