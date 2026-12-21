---
type: CommandRun
title: Inspected projects.py CLI script structure
description: Hermes productivity projects script at ~/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py
resource: agentmemory://observation/obs_mtd8pexz_c9a34b88fd19
tags: ["argparse subcommand parser", "CLI directory navigation", "Hermes profiles skills scripts", "commandrun"]
timestamp: 2026-08-28T17:43:00.837212+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the projects.py CLI script, confirming it exists, is executable, and contains an argparse-based subcommand parser with a "use" command (line 675) linked to cmd_use (line 590) that performs a directory change (line 653). The file is 700 lines long and part of the Hermes productivity skills project.

## Facts
- File path: /Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py
- File is executable (-rwxr-xr-x), 29317 bytes, 700 lines
- cmd_use function defined at line 590
- build_parser function defined at line 656
- "use" subcommand registered at line 675 with args: name, --session, --note, bound to cmd_use
- cmd_use prints "-> cd {path}" indicating directory change behavior

## Concepts
- argparse subcommand parser
- CLI directory navigation
- Hermes profiles skills scripts

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 3 · Confidence: 1_
