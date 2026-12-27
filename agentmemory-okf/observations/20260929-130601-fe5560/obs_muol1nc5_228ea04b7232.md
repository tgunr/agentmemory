---
type: CommandRun
title: Located Hermes gateway process and listening ports
description: Searched for gateway child process and TCP listeners under /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_muol1nc5_228ea04b7232
tags: ["process discovery", "network port enumeration", "Hermes agent gateway", "commandrun"]
timestamp: 2026-09-30T20:53:37.249799+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Ran pgrep and lsof to identify the running Hermes gateway child process and any TCP ports it listens on. Found the gateway supervisor process (PID 75660) launched via osascript/JavaScript wrapper, plus a Python 3.14 process (PID 75669). No hermes-related TCP listening ports appeared in the lsof output.

## Facts
- Hermes agent root: /Users/davec/.hermes/hermes-agent
- Gateway wrapper PID 75660: osascript -l JavaScript invoking hermes gateway run --external-supervisor
- Gateway logs: /Users/davec/.hermes/logs/gateway.log and /Users/davec/.hermes/logs/gateway.error.log
- Python process PID 75669 found: python-3.14.7+20240901-darwin-arm64
- lsof TCP listener grep for hermes returned no visible listening ports in output

## Concepts
- process discovery
- network port enumeration
- Hermes agent gateway

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.hermes/logs/gateway.log`
- `/Users/davec/.hermes/logs/gateway.error.log`

_Importance: 4 · Confidence: 1_
