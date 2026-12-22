---
type: CommandRun
title: Diff comparison of base vs web opportunity_scanner packages
description: Terminal diff command in /home/davec/.hermes/kanban/workspaces/t_8742a3cd
resource: agentmemory://observation/obs_mxw2pn7a_660fe7d57cf4
tags: ["file diff comparison", "command-line interface divergence", "opportunity_scanner package", "commandrun"]
timestamp: 2026-12-20T16:41:40.534662+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 5
confidence: 1
---
# Summary

A terminal diff command compared the base and web variants of the opportunity_scanner package in a Hermes kanban workspace. The diff revealed that __init__.py docstrings differ and cli.py has diverged significantly: the base version supports config validation and classify subcommands, while the web version implements a collect subcommand backed by fetch, items, state, and web modules. The command returned exit code 1, indicating differences were found between the compared files.

## Facts
- Command compared base/opportunity_scanner and web/opportunity_scanner directories using diff
- __init__.py files differ: docstring changed from "Command-line interface for the opportunity scanner" to "Command line for the collectors"
- cli.py differs substantially: base has config validation and classify entry points; web has collect subcommand with --config, --dry-run, --source, --json flags
- web version cli.py imports from .config, .fetch, .items, .state, .web modules; defines __all__ = ["collect_main", "main"]
- web version defines _select_sources() filtering web sources from config.enabled_sources()
- Command exited with code 1 because diff detected file differences
- Task ID: 67259add-11f7-4dcd-8262-6165450b096f

## Concepts
- file diff comparison
- command-line interface divergence
- opportunity_scanner package

## Files
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/opportunity_scanner/config.py`
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/opportunity_scanner/__init__.py`
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/opportunity_scanner/cli.py`
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/opportunity_scanner/__main__.py`
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/web/opportunity_scanner/config.py`
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/web/opportunity_scanner/__init__.py`
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/web/opportunity_scanner/cli.py`
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/web/opportunity_scanner/__main__.py`

_Importance: 5 · Confidence: 1_
