---
type: FileRead
title: Read gateway.py service management helpers (offset 4790)
description: Lines 4790-4860 of hermes_cli/gateway.py
resource: agentmemory://observation/obs_mxyfcs53_bbf10225b00a
tags: ["systemd", "launchd", "service lifecycle", "gateway supervision", "fileread"]
timestamp: 2026-12-22T08:11:07.767760+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 3
confidence: 1
---
# Summary

Read a slice of gateway.py covering service backend detection, service stop logic, self-targeting refusal guard, runtime health printing, and the _cmd_run entrypoint. These are utility/command functions for gateway service lifecycle management.

## Facts
- _installed_service_kind_for / _installed_service_kind determine installed service backend (systemd/launchd/windows)
- _stop_installed_service stops installed service, handling CalledProcessError and RuntimeError for windows
- _refuse_from_inside_gateway blocks self-targeting stop/restart/uninstall from inside gateway process (#92560)
- _print_runtime_health prints recent gateway health lines
- _cmd_run validates listen address, redirects to s6 supervision, sets external supervisor env, then calls run_gateway
- _cmd_setup begins at line 4860

## Concepts
- systemd
- launchd
- service lifecycle
- gateway supervision

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/gateway.py`

_Importance: 3 · Confidence: 1_
