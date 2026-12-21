---
type: CommandRun
title: Found quick_commands references in hermes-agent cli.py
description: grep for quick_commands in /Users/davec/.hermes/hermes-agent/cli.py
resource: agentmemory://observation/obs_mt32hdcv_e5f832d8af13
tags: ["quick_commands", "CLI configuration", "user-defined shell commands", "hermes-agent", "commandrun"]
timestamp: 2026-08-21T14:51:06.073698+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

Searched cli.py for quick_commands usage and found two code paths: one that lists configured quick commands at startup (around line 9381) and another that executes a user-defined quick command by name (around line 12331). The implementation uses shell=True intentionally since quick commands are user-defined shell commands stored in config.

## Facts
- quick_commands retrieved from config at lines 9381 and 12331 in cli.py
- Lines 9382-9384 display configured quick commands when no query is provided
- Lines 12332-12333 match a base command against quick_commands and retrieve qcmd
- Line 12339 comment notes shell=True is intentional because quick_commands are user-defined
- File path: /Users/davec/.hermes/hermes-agent/cli.py

## Concepts
- quick_commands
- CLI configuration
- user-defined shell commands
- hermes-agent

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
