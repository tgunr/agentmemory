---
type: CommandRun
title: Inspected Hermes CLI argv resolution and launcher script
description: Terminal grep and cat checks in the Hermes agent installation
resource: agentmemory://observation/obs_mun4rnrf_de1b76eb5787
tags: ["Hermes CLI", "Python subprocess argv resolution", "HERMES_BIN environment variable", "shell launcher bootstrap", "hermes_cli.main", "commandrun"]
timestamp: 2026-09-29T20:30:11.209842+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 4
confidence: 1
---
# Summary

The terminal command inspected how kanban dispatch constructs the Hermes subprocess command and how the installed launcher bootstraps Python. This is relevant to diagnosing worker CLI invocation, environment variables, and path differences between source and launcher execution.

## Facts
- grep found _resolve_hermes_argv defined at line 2534 in /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py; it resolves the hermes invocation for Popen using HERMES_BIN, a same-directory executable, then the running interpreter as [sys.executable, -m, hermes_cli.main].
- The same file calls *_resolve_hermes_argv() at line 2704, and grep also found a return of [sys.executable, -m, hermes_cli.main] at line 2473.
- The launcher /Users/davec/.hermes/hermes-agent/.hermes/bin/hermes is a POSIX shell script that execs a specific Python 3.14.7 build with -I and a -c bootstrap; it clears PYTHONHOME and PYTHONPATH, inserts /Users/davec/.hermes/hermes-agent into sys.path, sets HERMES_HOME to the existing value or default via hermes_constants.get_default_hermes_root, supports --print-runtime-command and --run-module, passes original arguments through, then calls hermes_cli.main.
- The .hermes/bin directory contains executable hermes and hermes-acp scripts dated Sep 27 11:36; the command exited with code 0.

## Concepts
- Hermes CLI
- Python subprocess argv resolution
- HERMES_BIN environment variable
- shell launcher bootstrap
- hermes_cli.main

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes`
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes-acp`

_Importance: 4 · Confidence: 1_
