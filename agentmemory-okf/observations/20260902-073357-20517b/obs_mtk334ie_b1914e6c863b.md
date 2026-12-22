---
type: CommandRun
title: Inspected TERMINAL_* env vars and config bridging for TERMINAL_CWD
description: Compared processes 6513 and 6475; grep Hermes CLI source for TERMINAL_CWD references
resource: agentmemory://observation/obs_mtk334ie_b1914e6c863b
tags: ["environment variables", "terminal configuration", "Hermes CLI", "workspace bridging", "TERMINAL_CWD", "commandrun"]
timestamp: 2026-09-02T12:40:06.036621+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic command to compare terminal-related environment variables between two processes and searched the Hermes CLI codebase for TERMINAL_CWD usage. Process 6513 is configured for SSH-backed terminal execution with CWD at /Users/davec and full container/resource settings, while process 6475 has no terminal environment variables. The codebase shows TERMINAL_CWD bridges config.yaml, .env, workspace state, and process working directory across multiple modules.

## Facts
- PID 6513 has TERMINAL_CWD=/Users/davec, TERMINAL_ENV=ssh, TERMINAL_SSH_HOST=192.168.88.7, TERMINAL_SSH_USER=davec, TERMINAL_SSH_PORT=22, TERMINAL_SSH_KEY=~/.ssh/id_rsa
- PID 6513 terminal image=nikolaik/python-nodejs:python3.11-nodejs20, timeout=180s, lifetime=300s, persistent shell=True, container CPU=1/memory=5120/disk=51200
- PID 6475 has no TERMINAL_* or MESSAGING_* environment variables set
- TERMINAL_CWD is referenced in plugins.py, config.py, web_server.py, config_defaults.py, cli_commands_mixin.py, and kanban_db.py within ~/.hermes/hermes-agent/hermes_cli/
- config.py warns when TERMINAL_CWD is set in .env instead of config.yaml; cli_commands_mixin.py sets os.environ["TERMINAL_CWD"] from workspace tree path at line 1368

## Concepts
- environment variables
- terminal configuration
- Hermes CLI
- workspace bridging
- TERMINAL_CWD

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/plugins.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_server.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py`

_Importance: 5 · Confidence: 1_
