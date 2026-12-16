---
type: discovery
title: System environment and agent process inspection
description: Inspecting Hermes agent processes, logs, and Python environment
resource: agentmemory://observation/obs_mvum0n9r_2bc5802b510c
tags: ["process inspection", "launchctl", "python interpreter", "git-based recovery", "hermes-agent", "discovery"]
timestamp: 2026-10-30T06:47:09.515507+00:00
source: agentmemory
session_id: 20261030_014458_fc51f2
importance: 4
confidence: 1
---
# Summary

The user ran a diagnostic command to inspect the running Hermes gateway process, its launchctl configuration, recent logs, and the available Python/tooling environment. This provides a baseline for the agent's execution context and identifies the specific Python interpreter being used.

## Facts
- The Hermes gateway process is running under PID 328 using a custom Python 3.14.9 interpreter.
- The agent root directory is ~/.hermes/hermes-agent.
- The system uses launchctl for managing Hermes services (e.g., ai.hermes.gateway).
- The gateway process includes a complex self-repair/recovery mechanism involving git-based blob verification.

## Concepts
- process inspection
- launchctl
- python interpreter
- git-based recovery
- hermes-agent

## Files
- `~/.hermes/hermes-agent`
- `~/.hermes/logs/gateway.log`

_Importance: 4 · Confidence: 1_
