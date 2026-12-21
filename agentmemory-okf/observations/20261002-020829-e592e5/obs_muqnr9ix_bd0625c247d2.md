---
type: CommandRun
title: Explored hermes CLI project command help
description: Ran hermes project create/use --help and invalid session command
resource: agentmemory://observation/obs_muqnr9ix_bd0625c247d2
tags: ["hermes CLI", "command-line interface", "project management", "commandrun"]
timestamp: 2026-10-02T07:45:03.991270+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 3
confidence: 1
---
# Summary

User inspected the hermes CLI help output for project management subcommands. The output shows how to create a project with metadata and folder bindings, and how to switch active projects. An attempt to run hermes session failed because the correct command is sessions.

## Facts
- hermes project create usage: hermes project create [-h] [--slug SLUG] [--primary PATH] [--description DESCRIPTION] [--icon ICON] [--color COLOR] [--board SLUG] [--use] name [folders ...]
- project create positional args: name (human name), folders (folder paths, first = primary)
- project create options: --slug, --primary, --description, --icon, --color, --board, --use
- hermes project use usage: hermes project use [-h] [project]; project is id or slug, omit to clear
- hermes session is not a valid command; suggestion: sessions
- Command executed from ~/.hermes directory

## Concepts
- hermes CLI
- command-line interface
- project management

## Files
- `~/.hermes`

_Importance: 3 · Confidence: 1_
