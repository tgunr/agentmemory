---
type: CommandRun
title: Attempt to list hermes projects and identify gateway process
description: Running diagnostic commands in hermes-agent directory
resource: agentmemory://observation/obs_mvwzfeu2_4d89b3744c31
tags: ["CLI command syntax", "process management", "hermes-agent", "commandrun"]
timestamp: 2026-10-31T22:38:05.779613+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 3
confidence: 1
---
# Summary

The attempt to list projects and locate the active hermes gateway process failed. The command syntax for 'projects' was incorrect, and no running gateway process was identified in the environment.

## Facts
- Command `hermes projects list` failed; 'projects' is not a valid subcommand.
- Suggested valid command: `project`.
- The gateway process (hermes_cli.main) was not found via pgrep.

## Concepts
- CLI command syntax
- process management
- hermes-agent

_Importance: 3 · Confidence: 1_
