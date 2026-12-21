---
type: CommandRun
title: Located request_restart definitions in hermes-agent gateway
description: grep/sed inspection of restart-related code paths
resource: agentmemory://observation/obs_mx8zjhkc_01e6cfe1acb3
tags: ["request_restart", "hermes-agent gateway restart flow", "commandrun"]
timestamp: 2026-12-04T12:54:12.396686+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 5
confidence: 1
---
# Summary

A terminal command searched the hermes-agent gateway package for request_restart definitions and usages, then printed relevant class attributes from run.py. The search found two definition sites: a module-level function in restart_when_idle.py and a method in run_shutdown.py, plus restart state fields in the main run.py class. This maps the restart request entry points across the codebase.

## Facts
- restart_when_idle.py:138 defines request_restart(runner, *, detached: bool, via_service: bool) -> bool
- run_shutdown.py:1606 defines method request_restart(self, *, detached: bool = False, via_service: bool = False) -> bool
- run.py lines 3320-3360 show class-level restart state attributes including _restart_requested, _restart_task, _restart_detached, _restart_via_service
- Command exit code was 0, status ok, duration 483ms

## Concepts
- request_restart
- hermes-agent gateway restart flow

## Files
- `~/.hermes/hermes-agent/gateway/restart_when_idle.py`
- `~/.hermes/hermes-agent/gateway/run_shutdown.py`
- `~/.hermes/hermes-agent/gateway/run.py`

_Importance: 5 · Confidence: 1_
