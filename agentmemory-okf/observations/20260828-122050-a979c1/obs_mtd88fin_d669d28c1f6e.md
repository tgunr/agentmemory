---
type: file_edit
title: Added 'use' subcommand to projects.py argument parser
description: projects.py CLI argument parser modification
resource: agentmemory://observation/obs_mtd88fin_d669d28c1f6e
tags: ["argparse subparser", "Python CLI command", "undefined variable Pyright", "file_edit"]
timestamp: 2026-08-28T17:29:48.429225+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 5
confidence: 1
---
# Summary

A new \"use\" subcommand was added to the projects.py argument parser with name, --session, and --note arguments, wired to cmd_use handler. The patch applied successfully but Pyright flags cmd_use as undefined, indicating the handler function likely needs to be implemented.

## Facts
- Modified /Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py
- Added argparse subparser \"use\" with positional \"name\", optional \"--session\" and \"--note\" arguments
- Set default func=cmd_use for the new subcommand
- Inserted between \"switch\" and \"detect\" subparsers around line 568
- Lint status ok
- Pyright reports \"cmd_use\" is not defined [reportUndefinedVariable] at line 568

## Concepts
- argparse subparser
- Python CLI command
- undefined variable Pyright

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 5 · Confidence: 1_
