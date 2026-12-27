---
type: CommandRun
title: Attempted commit of /projects slash-command feature; pre-commit lint failed (ruff missing)
description: hermes-agent repo: git commit, then git log -1 and git status --short
resource: agentmemory://observation/obs_mvwp1pnj_cabb8a1108b7
tags: ["git commit", "pre-commit hook", "lefthook", "ruff", "slash command", "project switching", "session move", "TUI CLI Desktop", "commandrun"]
timestamp: 2026-10-31T17:47:30.459891+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 5
confidence: 1
---
# Summary

The agent attempted to commit a feature adding /projects as a first-class slash command across TUI, CLI, and Desktop surfaces, with resolution/list rules in hermes_cli/projects_switch.py and session re-homing via domain/projects.ts::moveSessionInto. The lefthook pre-commit hook ran and the python lint step failed because ruff is not installed (exit 127). git log still shows the previous commit 525d989ccd and git status shows the /projects files remain staged or unstaged rather than committed, so the commit appears to have been blocked or not completed.

## Facts
- Commit message: "feat(projects): /projects lists and switches Projects on TUI, CLI and Desktop"
- lefthook pre-commit v2.2.1 ran; python lint step failed: sh: ruff: command not found (exit status 127)
- git log -1 shows HEAD as 525d989ccd fix(models_dev): agentic model list drops windows below the 64K minimum (prior commit, not the new feat message)
- git status shows staged: apps/desktop/src/lib/desktop-slash-registry.json, gateway/run_busy.py, gateway/session_commands.py, gateway/slash_commands_session.py, hermes_cli/cli_session_mixin.py, hermes_cli/commands.py, hermes_cli/commands_platforms.py, hermes_cli/projects_switch.py (new)
- git status shows unstaged: agent/agent_init_ollama.py, hermes_cli/config_defaults.py
- Overall command exit_code: 0

## Concepts
- git commit
- pre-commit hook
- lefthook
- ruff
- slash command
- project switching
- session move
- TUI CLI Desktop

## Files
- `agent/agent_init_ollama.py`
- `apps/desktop/src/lib/desktop-slash-registry.json`
- `gateway/run_busy.py`
- `gateway/session_commands.py`
- `gateway/slash_commands_session.py`
- `hermes_cli/cli_session_mixin.py`
- `hermes_cli/commands.py`
- `hermes_cli/commands_platforms.py`
- `hermes_cli/config_defaults.py`
- `hermes_cli/projects_switch.py`

_Importance: 5 · Confidence: 1_
