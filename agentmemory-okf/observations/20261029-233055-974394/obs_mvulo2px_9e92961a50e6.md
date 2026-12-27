---
type: CommandRun
title: Hermes status check reveals old gateway process on mini
description: Queried ~/.hermes/state.db message 226425 via hermes_tools.terminal
resource: agentmemory://observation/obs_mvulo2px_9e92961a50e6
tags: ["codesign identity auto-discovery", "Electron app packaging", "launchd daemon", "process supervisor", "gateway restart", "Hermes storage optimization", "commandrun"]
timestamp: 2026-10-30T06:37:23.009113+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

An execute_code call queried the Hermes state database and returned a status report covering three items: a previously fixed npm pack failure, a clean Hermes update, and a loose end where the mini gateway is still running old code (pid 47529) under process_supervisor.sh rather than the idle launchd job. A deliberate gateway restart is needed but was not performed because it would interrupt the current conversation.

## Facts
- npm run pack (proc_b2d3d4810207) previously failed; fixed with CSC_IDENTITY_AUTO_DISCOVERY=false, ad-hoc signed, exit 0, asar 8,797,180 bytes
- hermes update --no-gateway-restart (proc_f679acb9287d) clean: Already up to date! [main @ 088f657ecf], skills synced across 7 profiles
- hermes sessions optimize-storage pending (new index layout), safe and interruptible
- Live gateway on mini is pre-update code: pid 47529, up 1 day 12h, managed by process_supervisor.sh, not the launchd job ai.hermes.gateway
- launchd job ai.hermes.gateway idle, exits 75: "The host gateway already serves profile 'default' — nothing to start"
- hermes gateway restart on mini needed; drops live sessions briefly, desktop reconnects, session persists

## Concepts
- codesign identity auto-discovery
- Electron app packaging
- launchd daemon
- process supervisor
- gateway restart
- Hermes storage optimization

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
