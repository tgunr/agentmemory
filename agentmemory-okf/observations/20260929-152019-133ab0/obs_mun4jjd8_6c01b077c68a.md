---
type: CommandRun
title: Inspected Hermes agent install, CLI, dependencies, and kanban directories
description: Terminal exploration of ~/.hermes/hermes-agent and related paths
resource: agentmemory://observation/obs_mun4jjd8_6c01b077c68a
tags: ["Hermes agent", "Python packaging", "exact dependency pinning", "supply-chain security", "CLI module layout", "kanban boards", "commandrun"]
timestamp: 2026-09-29T20:23:52.264613+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 6
confidence: 1
---
# Summary

A terminal inspection mapped the local Hermes agent installation, CLI modules, Python packaging policy, and kanban storage directories. The results show a tightly pinned dependency strategy and a multi-module state/CLI layout, which is useful context for later updates, repair, or environment investigations.

## Facts
- ~/.hermes/hermes-agent contains hermes, hermes_agent.egg-info, hermes_bootstrap.py, hermes_cli, setup-hermes.sh, setup-hermes.ps1, and many hermes_state_* modules plus hermes_constants.py, hermes_logging.py, hermes_platform, hermes_time.py, and hermes_yaml.py.
- ~/.hermes/hermes-agent/hermes_cli contains __init__.py, _early_recovery.py, _install_repair.py, _launchers.py, _old_updater.py, _parser.py, _scan_venv_blockers.py, _secrets_common.py, _startup_fast.py, _subprocess_compat.py, _update_takeover.py, active_sessions.py, agent_import_sync.py, agent_import.py, agent_plugins.py, AGENTS.md, anon_auth.py, anon_sign_in_cli.py, and anon_sign_in.py.
- ~/.hermes/hermes-agent/pyproject.toml declares project name hermes-agent, version 0.0.0, description "The self-improving AI agent — creates skills from experience, improves them during use, and runs anywhere", author Nous Research, MIT license, and requires-python >=3.11,<3.15.
- Core dependencies are exact-pinned to ==X.Y.Z rather than ranges, with the policy that only packages used by every Hermes session belong in core dependencies and provider-specific packages go in extras.
- The exact-pin rationale cites the Mini Shai-Hulud worm and mistralai 2.4.6 on PyPI; a range could have pulled the malicious release before quarantine, and pins should be followed by hermes pm lock after changes.
- One listed core dependency is openai==2.24.0 with marker python_version >= '3.14'.
- The ps aux grep for dispatcher returned no matching processes.
- ~/.hermes/kanban/ contains boards, logs, and workspaces.

## Concepts
- Hermes agent
- Python packaging
- exact dependency pinning
- supply-chain security
- CLI module layout
- kanban boards

## Files
- `~/.hermes/hermes-agent/pyproject.toml`
- `~/.hermes/hermes-agent/hermes_cli`
- `~/.hermes/kanban`

_Importance: 6 · Confidence: 1_
