---
type: CommandRun
title: Inspect Heremes gateway process env and command-line args
description: Probed PID 17969 environment variables and full command line on macOS
resource: agentmemory://observation/obs_mvw8f894_a07f8ec8779c
tags: ["macOS launchd service supervision", "process environment inspection with ps eww", "Hermes gateway CLI", "external supervisor mode", "commandrun"]
timestamp: 2026-10-31T10:02:07.621808+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 5
confidence: 1
---
# Summary

Inspected PID 17969 and confirmed it is a Hermes gateway process launched via the ai.hermes.gateway launchd label and marked as a supervised child with HERMES_HOME at /Users/davec/.hermes. The args show it running in external-supervisor mode, indicating a launcher/supervisor architecture manages the gateway.

## Facts
- Command run from /Users/davec: ps eww -p 17969 piped through tr/grep for HERMES|KILO|JEV env vars
- HERMES_HOME=/Users/davec/.hermes
- HERMES_SUPERVISED_CHILD=1
- HERMES_LAUNCHD_LABEL=ai.hermes.gateway
- No KILO or JEV environment variables matched
- Process command line entry point comes from hermes_cli.main import main
- PermissionError traceback is echoed inside the command line output
- Final args: gateway run --external-supervisor
- Exit code 0, no error

## Concepts
- macOS launchd service supervision
- process environment inspection with ps eww
- Hermes gateway CLI
- external supervisor mode

## Files
- `/Users/davec/.hermes`

_Importance: 5 · Confidence: 1_
