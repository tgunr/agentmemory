---
type: CommandRun
title: Read backend-health.ts readiness constants and interfaces
description: Terminal: sed -n 1,80p ~/.hermes/hermes-agent/apps/desktop/electron/backend-health.ts
resource: agentmemory://observation/obs_mxm9lvjq_6a9e91e511f6
tags: ["backend health check", "readiness polling", "Electron backend boot", "timeout configuration", "connection refused detection", "commandrun"]
timestamp: 2026-12-13T19:57:00.278629+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

A terminal command read the first 80 lines of backend-health.ts, exposing the Hermes desktop Electron backend's readiness-checking configuration. The file defines boot wait budgets, poll intervals, health probe timeouts, and a HermesReadyOptions interface supporting credentialed probes and socket-bound detection to avoid polling dead ports. These constants directly control how quickly the frontend declares a backend ready or dead, impacting connection recovery and orphaned process prevention.

## Facts
- Command completed in 92ms with status ok, no error
- File path: ~/.hermes/hermes-agent/apps/desktop/electron/backend-health.ts
- Uses relative import for shared modules because esbuild bundles electron/ without tsconfig paths
- DEFAULT_BACKEND_READY_POLL_MS = 500
- DEFAULT_HEALTH_PROBE_TIMEOUT_MS = 5_000 ms
- DEFAULT_BACKEND_READY_TIMEOUT_MS is imported from ../../shared/src/desktop-wait-budgets
- HermesReadyOptions interface includes fetchPublicJson, fetchJson, probeHealth, probeIsCredentialed, alreadyBound, sleep, now, timeoutMs, pollMs, healthProbeTimeoutMs
- isConnectionRefusedError checks error.code === 'ECONNREFUSED'
- Comment references issue #63454 regarding cold backend boot races tearing down healthy backends
- alreadyBound option lets callers fail fast on refused connections when socket bind is confirmed

## Concepts
- backend health check
- readiness polling
- Electron backend boot
- timeout configuration
- connection refused detection

## Files
- `~/.hermes/hermes-agent/apps/desktop/electron/backend-health.ts`

_Importance: 4 · Confidence: 1_
