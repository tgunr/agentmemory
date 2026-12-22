---
type: CommandRun
title: Inspected run_inbound.py imports and quick_command CLI references
description: Ran grep via hermes_tools.terminal in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mu6wvefx_aa994086122a
tags: ["Python imports", "CLI quick commands configuration", "hermes-agent gateway", "commandrun"]
timestamp: 2026-09-18T12:04:50.009528+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 4
confidence: 1
---
# Summary

Inspected the import structure of gateway/run_inbound.py and located all quick_commands configuration references across hermes_cli modules to understand how quick commands are wired into the CLI and gateway inbound handling.

## Facts
- gateway/run_inbound.py imports: __future__ annotations, logging, typing TYPE_CHECKING, asyncio, concurrent.futures, dataclasses, json, os, re, time, contextlib suppress, gateway.config.Platform, gateway.platforms.base.EphemeralReply, gateway.platforms.event.MessageEvent/MessageType, gateway.run_common._UNSET, gateway.run_inbound_unauthorized, gateway.session, gateway.turn_lease.TurnLeaseTimeoutError
- quick_command references found in hermes_cli/bang_shell.py (lines 93, 117), hermes_cli/cli_info_mixin.py (lines 335-338), hermes_cli/config_defaults.py (line 1596), hermes_cli/config.py (line 3235)
- Execution took 74.3 seconds on a reused remote kernel; 1464 bytes of output captured

## Concepts
- Python imports
- CLI quick commands configuration
- hermes-agent gateway

## Files
- `gateway/run_inbound.py`
- `hermes_cli/bang_shell.py`
- `hermes_cli/cli_info_mixin.py`
- `hermes_cli/config_defaults.py`
- `hermes_cli/config.py`

_Importance: 4 · Confidence: 1_
