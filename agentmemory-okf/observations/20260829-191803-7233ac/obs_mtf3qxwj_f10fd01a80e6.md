---
type: CommandRun
title: hermes_cli serve processes and gateway profile inspection
description: Terminal command output showing running hermes_cli processes with profiles
resource: agentmemory://observation/obs_mtf3qxwj_f10fd01a80e6
tags: ["hermes_cli", "process profiling", "launchctl", "HERMES_HOME", "gateway service", "commandrun"]
timestamp: 2026-08-30T00:59:46.336490+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

The command inspected running hermes_cli processes to determine which profiles are active. Two serve processes were found using profiles "ai" and "default" respectively on port 0, while the gateway process runs without an explicit --profile flag and its HERMES_HOME points to /Users/davec/.hermes. The launchctl query did not reveal a profile setting for the gateway service.

## Facts
- PID 36422 runs hermes_cli.main --profile ai serve --host 127.0.0.1 --port 0
- PID 99754 runs hermes_cli.main --profile default serve --host 127.0.0.1 --port 0
- Gateway PID 70316 runs hermes_cli.main gateway run --replace --external-supervisor without --profile
- Gateway HERMES_HOME is /Users/davec/.hermes
- launchctl print for ai.hermes.gateway did not return profile information

## Concepts
- hermes_cli
- process profiling
- launchctl
- HERMES_HOME
- gateway service

## Files
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`
- `/Users/davec/.hermes/hermes-agent/.venv/bin/python`
- `/Users/davec/.hermes/logs/gateway.error.log`

_Importance: 5 · Confidence: 1_
