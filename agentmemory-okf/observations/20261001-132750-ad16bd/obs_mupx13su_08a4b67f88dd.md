---
type: CommandRun
title: Inspected hermes profile delete CLI command
description: Ran --help and searched for delete implementation in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mupx13su_08a4b67f88dd
tags: ["CLI command profile deletion", "hermes CLI", "commandrun"]
timestamp: 2026-10-01T19:16:53.499015+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 3
confidence: 1
---
# Summary

The user inspected the hermes profile delete command to learn its interface. The help output shows it requires a profile_name positional argument and supports a -y/--yes flag to skip confirmation. The subsequent grep for the delete implementation produced no visible results, so the code location was not identified from this observation.

## Facts
- Command: hermes profile delete [-h] [-y] profile_name
- Positional argument: profile_name — Profile to delete
- Option -h/--help: show help message and exit
- Option -y/--yes: Skip confirmation prompt
- Exit code 0; no error
- Grep for def cmd_profile_delete in hermes_cli/*.py returned no visible output; implementation not confirmed

## Concepts
- CLI command profile deletion
- hermes CLI

## Files
- `~/.hermes/hermes-agent/hermes_cli/*.py`

_Importance: 3 · Confidence: 1_
