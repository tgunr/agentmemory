---
type: CommandRun
title: Investigated Hermes gateway port configuration
description: Searched entry_points and config.yaml for port settings; checked TCP connections for PID 75669
resource: agentmemory://observation/obs_muol1stl_9f589c18a856
tags: ["Hermes gateway configuration", "config.yaml transport setting", "port discovery", "commandrun"]
timestamp: 2026-09-30T20:53:44.358010+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Ran shell commands to determine where the Hermes gateway listens by checking entry point Python files, config.yaml, and active TCP connections for a process. The search revealed transport: auto in config.yaml but no explicit port configuration, and no TCP sockets for the inspected PID.

## Facts
- Searched /Users/davec/.hermes/hermes-agent/hermes_cli/entry_points*.py for port/GATEWAY_PORT/8765/8766 — no matches returned
- /Users/davec/.hermes/config.yaml line 1123 contains transport: auto; lines 184 and 207 contain portal_url settings
- lsof -nP -p 75669 returned no TCP connections for that process
- No explicit gateway listen port was identified from the searched locations

## Concepts
- Hermes gateway configuration
- config.yaml transport setting
- port discovery

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/entry_points*.py`

_Importance: 4 · Confidence: 1_
