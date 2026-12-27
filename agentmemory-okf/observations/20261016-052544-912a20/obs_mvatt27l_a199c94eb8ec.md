---
type: CommandRun
title: Inspected Kilo application startup logs
description: Ran wc/tail on ~/Library/Logs/Kilo/main.log (2100 lines)
resource: agentmemory://observation/obs_mvatt27l_a199c94eb8ec
tags: ["application startup logs", "kilo-server", "mcp endpoint", "conda bridge", "local inference", "commandrun"]
timestamp: 2026-10-16T10:29:49.038368+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 3
confidence: 1
---
# Summary

Inspected the tail of Kilo's main log to verify application startup. The log shows a successful boot sequence with all major features initialized, the MCP agent endpoint on port 57504, the main server ready on port 4096, and the conda bridge sidecar started. A warning about an unknown feature flag "notebook-host-telemetry" was noted but is non-critical.

## Facts
- Log file has 2100 lines at ~/Library/Logs/Kilo/main.log
- kilo-server agent tool endpoint listening on http://127.0.0.1:57504/mcp
- kilo-server ready at http://127.0.0.1:4096, version 7.8.8
- Unknown feature flag "notebook-host-telemetry"; returning default value false
- conda-bridge-sidecar v0.1.18 at /Applications/Kilo.app/Contents/Resources/bridge/python/bin/python3.11
- Local inference registered with managed provider "kilo-desktop-model-server"
- Features prepared: kilo-server, kilo-ui, privacy, workspace, browser, kilo-marketplace, notebook, files, terminal, todos, environments, local-inference, git

## Concepts
- application startup logs
- kilo-server
- mcp endpoint
- conda bridge
- local inference

## Files
- `~/Library/Logs/Kilo/main.log`

_Importance: 3 · Confidence: 1_
