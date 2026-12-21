---
type: CommandRun
title: Grep for HERMES_HOME/HERMES_PROFILE usage in Hermes agent codebase
description: Searched hermes_cli modules for environment variable reads and defaults
resource: agentmemory://observation/obs_mt4mww7h_041da5630db3
tags: ["环境变量配置", "environment variable configuration", "HERMES_HOME", "os.environ.get", "commandrun"]
timestamp: 2026-08-22T17:10:48.841417+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 5
confidence: 1
---
# Summary

A terminal grep identified all locations in the Hermes agent codebase where HERMES_HOME and HERMES_PROFILE are read from the environment or assigned defaults. The variable is used across startup, configuration, container boot, dashboard, and module loading logic, with fallbacks ranging from ~/.hermes to /opt/data depending on the component.

## Facts
- Command ran in ~/.hermes/hermes-agent, grepping hermes_cli/*.py, hermes_state*.py, hermes_constants.py for HERMES_HOME/HERMES_PROFILE with getenv/environ/def/default context
- hermes_cli/_startup_fast.py reads HERMES_HOME via os.environ.get at lines 109 and 129 for profile redirection probes
- hermes_cli/env_loader.py resolves home_path with fallback to Path.home() / ".hermes" at line 489
- hermes_cli/container_boot.py defaults HERMES_HOME to "/opt/data" at line 601
- hermes_cli/config.py supports HERMES_HOME_MODE environment variable override at line 818
- HERMES_HOME is referenced for terminal sessions, plugins, backups, state snapshots, and LSP binaries across config_defaults.py
- hermes_cli/dashboard_procs.py reads HERMES_HOME from another process's environment via psutil at line 154

## Concepts
- 环境变量配置
- environment variable configuration
- HERMES_HOME
- os.environ.get

## Files
- `hermes_cli/_startup_fast.py`
- `hermes_cli/backup.py`
- `hermes_cli/codex_runtime_plugin_migration.py`
- `hermes_cli/config_defaults.py`
- `hermes_cli/config.py`
- `hermes_cli/container_boot.py`
- `hermes_cli/dashboard_procs.py`
- `hermes_cli/default_soul.py`
- `hermes_cli/env_loader.py`
- `hermes_cli/gateway.py`

_Importance: 5 · Confidence: 1_
