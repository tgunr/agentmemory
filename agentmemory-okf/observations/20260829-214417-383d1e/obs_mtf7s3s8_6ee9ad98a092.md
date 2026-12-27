---
type: Search
title: Search hermes-agent for quick_command references
description: Locates source files and tests implementing quick commands
resource: agentmemory://observation/obs_mtf7s3s8_6ee9ad98a092
tags: ["quick commands", "slash commands", "CLI configuration", "TUI gateway", "search"]
timestamp: 2026-08-30T02:52:39.076553+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 3
confidence: 1
---
# Summary

A grep across the hermes-agent tree identified the implementation touchpoints for quick commands: config defaults and config parsing, bang_shell integration, the main CLI entry point, and TUI gateway tool methods, alongside dedicated and related tests and user docs.

## Facts
- Source files referencing quick commands: hermes_cli/config.py, hermes_cli/config_defaults.py, hermes_cli/bang_shell.py, cli.py, tui_gateway/methods_tools.py
- Test files: tests/cli/test_quick_commands.py, tests/tui_gateway/test_subprocess_encoding.py, tests/e2e/test_platform_commands.py, tests/gateway/test_update_streaming.py, tests/gateway/test_config.py, tests/gateway/test_slash_access_dispatch.py, tests/test_tui_gateway_server.py
- Documentation files: website/docs/user-guide/cli.md, configuration.md, reference/slash-commands.md plus Chinese i18n translations
- hermes-agent root contains agent/, acp_adapter/, apps/, cli.py, batch_runner.py, ui-tui/, web/, website/

## Concepts
- quick commands
- slash commands
- CLI configuration
- TUI gateway

## Files
- `hermes-agent/hermes_cli/config.py`
- `hermes-agent/hermes_cli/config_defaults.py`
- `hermes-agent/hermes_cli/bang_shell.py`
- `hermes-agent/cli.py`
- `hermes-agent/tui_gateway/methods_tools.py`
- `hermes-agent/tests/cli/test_quick_commands.py`

_Importance: 3 · Confidence: 1_
