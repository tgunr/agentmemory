---
type: CommandRun
title: ImportError verifying command catalog entries
description: hermes_cli.commands module missing _TUI_HIDDEN symbol
resource: agentmemory://observation/obs_mt2zmk0y_dfac38bedd49
tags: ["Python import error", "Hermes command registry", "command catalog", "commandrun"]
timestamp: 2026-08-21T13:31:09.148979+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 4
confidence: 1
---
# Summary

A diagnostic Python script failed immediately with an ImportError because _TUI_HIDDEN is not defined in hermes_cli.commands. The script intended to confirm three slash commands appear in the command catalog, but the missing symbol prevented any verification from running.

## Facts
- Python diagnostic script attempted to import COMMAND_REGISTRY and _TUI_HIDDEN from hermes_cli.commands
- ImportError: cannot import name '_TUI_HIDDEN' from 'hermes_cli.commands' at /Users/davec/.hermes/hermes-agent/hermes_cli/commands.py
- Script was verifying that /classify, /route, and /optimize exist in the Hermes command catalog
- Shell exit code was 0 despite the Python traceback and error

## Concepts
- Python import error
- Hermes command registry
- command catalog

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`

_Importance: 4 · Confidence: 1_
