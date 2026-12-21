---
type: CommandRun
title: Explored Hermes usage data and CLI help for monitoring, insights, dashboard
description: Post-tool call terminal inspection of ~/.hermes directories and hermes CLI subcommands
resource: agentmemory://observation/obs_mtlp1y8f_0cefac599bfe
tags: ["Hermes CLI monitoring", "Hermes CLI insights", "Hermes dashboard", "usage.jsonl", "cost-snapshots", "commandrun"]
timestamp: 2026-09-03T15:42:48.969854+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 4
confidence: 1
---
# Summary

Inspected Hermes data directories and CLI help to understand available observability tooling. Found usage and cost snapshot files in ~/.hermes, and documented the monitoring, insights, and dashboard subcommands including their flags and behavior. The dashboard's --insecure flag is now a no-op due to security hardening.

## Facts
- ~/.hermes/usage/ contains usage.jsonl (378 bytes)
- ~/.hermes/cost-snapshots/ contains openrouter.json (315 bytes) and openrouter.lock (0 bytes)
- hermes monitoring command supports a `status` subcommand for showing monitoring settings, export state, and redaction posture
- hermes insights command accepts --days (default 30) and --source options to analyze token usage, costs, tool patterns, and activity trends
- hermes dashboard command supports --port (default 9119), --host (default 127.0.0.1), --insecure (deprecated/no-op), --skip-build, --isolated, --stop, --status, --no-open options, and a `register` subcommand for OAuth client registration
- Dashboard --insecure is deprecated and no longer disables authentication as of June 2026 hardening; public binds always require auth provider

## Concepts
- Hermes CLI monitoring
- Hermes CLI insights
- Hermes dashboard
- usage.jsonl
- cost-snapshots

## Files
- `~/.hermes/usage/usage.jsonl`
- `~/.hermes/cost-snapshots/openrouter.json`
- `~/.hermes/cost-snapshots/openrouter.lock`

_Importance: 4 · Confidence: 1_
