---
type: CommandRun
title: hermes config CLI help output
description: Inspected available config subcommands and set options
resource: agentmemory://observation/obs_muqo729y_3bdab29c6c5a
tags: ["Hermes Agent configuration", "CLI config management", "commandrun"]
timestamp: 2026-10-02T07:57:21.092300+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 2
confidence: 1
---
# Summary

Ran hermes config --help and hermes config set --help to discover available configuration management commands. Confirmed set accepts a dotted key path and value, with an optional --force flag for unrecognized keys.

## Facts
- hermes config supports subcommands: show, edit, get, set, unset, path, env-path, check, migrate
- hermes config set usage: hermes config set [-h] [--force] [key] [value]
- --force writes keys the running version does not recognize (unknown path under known section, or unknown top-level key)
- Example config keys: model, terminal.backend

## Concepts
- Hermes Agent configuration
- CLI config management

_Importance: 2 · Confidence: 1_
