---
type: FileRead
title: Read gateway/run.py terminal CWD and import section
description: Lines 2610-2669 of 32140 in /Users/davec/.hermes/hermes-agent/gateway/run.py
resource: agentmemory://observation/obs_mtk30xbi_22b4a49cb729
tags: ["terminal working directory resolution", "docker mount placeholder handling", "Python module imports", "fileread"]
timestamp: 2026-09-02T12:38:23.402841+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 4
confidence: 1
---
# Summary

Read a section of gateway/run.py that configures the terminal working directory for messaging platforms, resolving CWD_PLACEHOLDER values per backend (local vs docker mount-off vs docker mount-on), followed by a block of imports from gateway submodules including config, session, delivery, turn_lease, and session_state. This reveals how the gateway canonicalizes terminal CWD and which internal modules run.py depends on.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/gateway/run.py, total 32140 lines, 1556751 bytes
- Read lines 2610-2669; code resolves terminal working directory from TERMINAL_CWD env var via resolve_placeholder_terminal_cwd
- Placeholder contract covers three cases: local, docker mount-off, docker mount-on (see gateway/cwd_placeholder.py)
- Env vars used: TERMINAL_CWD, TERMINAL_ENV, MESSAGING_CWD, TERMINAL_DOCKER_MOUNT_CWD_TO_WORKSPACE
- Imports from gateway.cwd_placeholder, gateway.config, gateway.session, gateway.delivery, gateway.turn_lease, gateway.session_state

## Concepts
- terminal working directory resolution
- docker mount placeholder handling
- Python module imports

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 4 · Confidence: 1_
