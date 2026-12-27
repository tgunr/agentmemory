---
type: CommandRun
title: Searched codebase for 'No adapter available' messages
description: Ran grep in ~/.hermes/hermes-agent to find adapter availability warnings
resource: agentmemory://observation/obs_mxma7t8y_632768a9e45a
tags: ["adapter availability error handling", "No adapter available", "platform reconciliation", "commandrun"]
timestamp: 2026-12-13T20:14:03.730371+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

Executed a terminal grep to locate all Python occurrences of "No adapter available" across the hermes-agent codebase, excluding test files and .kilo directory. Three files were identified containing adapter unavailability warnings: two using platform.value in log messages and one referencing GitHub issue #85357. This search helps map where adapter fallback errors are surfaced in the gateway system.

## Facts
- Command: grep -rn "No adapter available" --include=*.py . | grep -v test | grep -v .kilo | head
- Found match in hermes_cli/gateway_bundled_env.py:7 referencing issue #85357
- Found match in gateway/run_adapters_recovery.py:41 using f-string with platform.value
- Found match in gateway/run_platform_reconcile.py:615 using logger.warning with platform.value
- Command exit code: 0, duration: 8357ms
- Working directory: /Users/davec/.hermes/hermes-agent

## Concepts
- adapter availability error handling
- No adapter available
- platform reconciliation

## Files
- `hermes_cli/gateway_bundled_env.py`
- `gateway/run_adapters_recovery.py`
- `gateway/run_platform_reconcile.py`

_Importance: 4 · Confidence: 1_
