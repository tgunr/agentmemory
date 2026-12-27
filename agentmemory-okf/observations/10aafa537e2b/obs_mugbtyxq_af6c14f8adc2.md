---
type: FileRead
title: Read hermes_constants.py lines 501-599
description: Hermes agent Node.js tree management and Windows lock-aware update logic
resource: agentmemory://observation/obs_mugbtyxq_af6c14f8adc2
tags: ["Node.js binary detection", "Windows file locking", "psutil process iteration", "Hermes-managed node tree", "árvore de node gerenciada pelo Hermes", "fileread"]
timestamp: 2026-09-25T02:13:33.082178+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Read a slice of hermes_constants.py revealing how the Hermes agent detects and manages a bundled Node.js toolchain. Key logic includes runnable-binary validation, presence checks for managed node/npm/npx shims, and a Windows-specific psutil-based check that blocks updating the managed Node tree while a desktop app holds a file lock, deferring the upgrade with a printed notice.

## Facts
- File: /Users/davec/.hermes/hermes-agent/hermes_constants.py
- Read offset 501, limit 100; file has 1649 total lines, 73669 bytes, truncated output
- node_tool_runnable(path) validates Node/npm/npx binaries via --version probe and executable check
- hermes_managed_node_tree_present(home) detects any Hermes-managed node/npm/npx shim on disk
- managed_node_tree_in_use(home) is Windows-only; uses psutil to detect running processes executing from managed Node dirs
- Windows locks running executables against delete/overwrite; updater must defer rewriting %HERMES_HOME%\\node while in use ([WinError 5] on npm.cmd), see #80926
- _print_managed_node_in_use_notice() prints a one-time deferral notice per process
- _fetch_url(url, timeout) fetches URL bytes via urllib.request, returns None on OSError

## Concepts
- Node.js binary detection
- Windows file locking
- psutil process iteration
- Hermes-managed node tree
- árvore de node gerenciada pelo Hermes

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`

_Importance: 4 · Confidence: 1_
