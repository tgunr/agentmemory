---
type: Search
title: Search for gateway restart lifecycle guard patterns
description: In hermes_cli directory for live-session interruption and restart flags
resource: agentmemory://observation/obs_mxman1na_3325ce702800
tags: ["gateway lifecycle guards", "deferred restart", "CLI flags", "search"]
timestamp: 2026-12-13T20:25:54.454456+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A grep across hermes_cli found two relevant files: gateway_lifecycle_guards.py implements the guard that refuses to restart/stop the gateway when live sessions or active agent runs would be interrupted, and subcommands/gateway.py defines the CLI flags (--force, --yes/--interrupt, --detach, --all) that control restart behavior. These together govern how the gateway handles interrupted sessions during restart.

## Facts
- Search pattern: "live session(s) would be interrupted|Refusing to restart the gateway|restart.*--yes|deferred restart"
- 18 total matches across 2 files
- gateway_lifecycle_guards.py line 92: "Refusing to {verb} the gateway: {count} live session(s) would be interrupted."
- gateway_lifecycle_guards.py lines 88-96: builds refusal message listing active work units and active agent runs
- subcommands/gateway.py lines 213-221: defines --all, --force, -y/--yes/--interrupt, --detach flags for gateway_restart command
- _INTERRUPT_HELP format string used for --yes/--interrupt help text

## Concepts
- gateway lifecycle guards
- deferred restart
- CLI flags

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/gateway_lifecycle_guards.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/subcommands/gateway.py`

_Importance: 5 · Confidence: 1_
