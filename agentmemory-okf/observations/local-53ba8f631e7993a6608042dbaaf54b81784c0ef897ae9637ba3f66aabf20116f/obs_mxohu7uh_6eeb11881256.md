---
type: Search
title: Search for process management tools
description: Investigating background process handling
resource: agentmemory://observation/obs_mxohu7uh_6eeb11881256
tags: ["process management", "background processes", "terminal session management", "process_manage", "search"]
timestamp: 2026-12-15T09:22:58.745884+00:00
source: agentmemory
session_id: local-53ba8f631e7993a6608042dbaaf54b81784c0ef897ae9637ba3f66aabf20116f
importance: 4
confidence: 1
---
# Summary

The user searched for how to manage and retrieve output from background processes. The search identified 'process_manage' as the primary tool for controlling terminal sessions and 'close_terminal' for UI management.

## Facts
- The tool 'process_manage' allows polling, waiting, sending input, or killing background processes.
- 'process_manage' with action 'wait' blocks until exit or timeout, returning partial output on timeout.
- 'process_manage' results are retrievable for up to 7 days via session_id.
- 'close_terminal' hides the UI tab without killing the background process.
- 'submit' appends a newline (Enter), whereas 'write' sends raw bytes.

## Concepts
- process management
- background processes
- terminal session management
- process_manage

_Importance: 4 · Confidence: 1_
