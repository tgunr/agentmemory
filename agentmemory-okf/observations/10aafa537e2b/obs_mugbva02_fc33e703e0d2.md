---
type: FileRead
title: Read Hermes Node bootstrap and healing logic
description: Lines 701-780 of hermes_constants.py
resource: agentmemory://observation/obs_mugbva02_fc33e703e0d2
tags: ["Node.js bootstrap", "Hermes managed node", "Windows/POSIX cross-platform", "ファイル読み込み", "fileread"]
timestamp: 2026-09-25T02:14:34.079745+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Read a section of hermes_constants.py covering Hermes-managed Node lifecycle: stale temp directory cleanup, bootstrapping Node via shell script on POSIX or portable zip on Windows, and healing broken trees with a per-process attempt guard. The code deliberately avoids touching user-owned Node installations (system, nvm, brew, Nix) and prevents shadowing the user toolchain on POSIX.

## Facts
- Read lines 701-780 of /Users/davec/.hermes/hermes-agent/hermes_constants.py
- Stale directory sweep removes node.old-* and node.new-* dirs older than 10 minutes to protect concurrent in-flight swaps
- _run_node_bootstrap sources scripts/lib/node-bootstrap.sh and runs a shell function via bash with HERMES_HOME and extra env
- bootstrap_hermes_managed_node installs a Hermes-managed Node tree under $HERMES_HOME/node and returns the npm path; never modifies user-owned toolchains
- On POSIX, bootstrap uses HERMES_NODE_SKIP_LINKS=1 to avoid shadowing user toolchain via ~/.local/bin
- heal_hermes_managed_node redownloads a broken managed Node tree at most once per process; Windows uses portable zip, POSIX uses heal_managed_node from the shell script
- Windows in-use deferral does not record the heal attempt so a later call can retry once the file is free

## Concepts
- Node.js bootstrap
- Hermes managed node
- Windows/POSIX cross-platform
- ファイル読み込み

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`

_Importance: 5 · Confidence: 1_
