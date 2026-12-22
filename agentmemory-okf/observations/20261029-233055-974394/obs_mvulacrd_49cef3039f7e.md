---
type: discovery
title: SSH diagnostic of Hermes environment on pro.local
description: Ran remote command to inspect connections, running processes, and Node versions
resource: agentmemory://observation/obs_mvulacrd_49cef3039f7e
tags: ["Hermes gateway", "process inspection", "Node.js version management", "SSH remote diagnostics", "discovery"]
timestamp: 2026-10-30T06:26:42.834280+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 4
confidence: 1
---
# Summary

A diagnostic SSH command was run against pro.local to inspect the Hermes runtime state. It found no connections.json, an active Hermes gateway supervised through osascript, the Hermes desktop application with helper processes, and multiple Node.js versions installed via nvm plus Homebrew and local bins. This establishes the current execution environment for Hermes tooling on that host.

## Facts
- ~/.hermes/connections.json is empty or missing on pro.local
- Hermes gateway running via osascript wrapper (PID 10099) executing hermes gateway run with external supervisor
- Hermes.app running on pro.local (PID 31893) with GPU helper (PID 31894) and network service helper (PID 31895)
- Python hermes-agent closure repair process running (PID 10103)
- Node versions via nvm: v12.22.12, v16.18.0, v19.0.0, v20.12.2, v20.15.0, v21.7.1, v22.6.0
- Node also present at /opt/homebrew/bin/node and /Users/davec/.local/bin/node with npm at /Users/davec/.local/bin/npm

## Concepts
- Hermes gateway
- process inspection
- Node.js version management
- SSH remote diagnostics

## Files
- `~/.hermes/connections.json`
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes`
- `/Applications/Hermes.app/Contents/MacOS/Hermes`
- `~/.nvm/versions/node`
- `/opt/homebrew/bin/node`
- `/Users/davec/.local/bin/node`

_Importance: 4 · Confidence: 1_
