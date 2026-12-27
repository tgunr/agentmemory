---
type: file_write
title: Created install-launchd.sh LaunchAgent installer script
description: Installs daily opportunity scan as macOS launchd agent
resource: agentmemory://observation/obs_mxw33kgf_6c9b8d3d1bde
tags: ["launchd", "LaunchAgent", "macOS scheduling", "bash installer", "file_write"]
timestamp: 2026-12-20T16:52:30.159342+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 5
confidence: 1
---
# Summary

A bash script was created to install or reinstall a launchd LaunchAgent for a daily opportunity scan. It validates config and python, substitutes placeholders via python, bootstraps the agent with gui/user domain fallback, and supports uninstall.

## Facts
- Script written to /home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/scripts/install-launchd.sh (2840 bytes)
- Label: com.carltoncrafted.opportunity-scanner, runs daily at 07:00
- Accepts PROJECT_DIR (default ~/opportunities), --python, --config, --uninstall args
- Template: scheduler/com.carltoncrafted.opportunity-scanner.plist with @PYTHON@, @PROJECT_DIR@, @CONFIG@ placeholders
- macOS-only; falls back to user domain if gui domain unavailable; logs to logs/scan.out.log and scan.err.log

## Concepts
- launchd
- LaunchAgent
- macOS scheduling
- bash installer

## Files
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/scripts/install-launchd.sh`

_Importance: 5 · Confidence: 1_
