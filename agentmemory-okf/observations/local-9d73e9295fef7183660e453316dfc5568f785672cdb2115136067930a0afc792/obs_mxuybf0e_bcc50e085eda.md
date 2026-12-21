---
type: FileRead
title: Read console_engine.py lines 635-679
description: Hermes CLI console engine configuration and session export commands
resource: agentmemory://observation/obs_mxuybf0e_bcc50e085eda
tags: ["CLI command implementation", "configuration management", "session export", "config migration", "fileread"]
timestamp: 2026-12-19T21:50:52.094574+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 3
confidence: 1
---
# Summary

The agent read a truncated section of console_engine.py containing console command implementations for configuration management and session export. The read covered config set/migrate commands, an export size guard, and the start of the sessions export command. This matters because it reveals the CLI's command structure and how configuration changes and session data exports are handled in the Hermes agent.

## Facts
- File: /home/davec/.hermes/hermes-agent/hermes_cli/console_engine.py
- Total lines: 890, file size: 41333 bytes, read was truncated
- Read range: lines 635-679, continuation hint: offset=680
- Functions observed: _config_set, _config_migrate, _guard_exports, _sessions_export
- _config_set calls hermes_cli.config.set_config_value with key and joined value args
- _config_migrate runs migrate_config(interactive=False, quiet=False) and warns on failures
- _guard_exports enforces per-session export budget via assert_exports_safe, raises ConsoleCommandError on ExportTooLarge
- _sessions_export parses --output, --source, --session-id and exports via store.maintenance.export_session

## Concepts
- CLI command implementation
- configuration management
- session export
- config migration

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/console_engine.py`

_Importance: 3 · Confidence: 1_
