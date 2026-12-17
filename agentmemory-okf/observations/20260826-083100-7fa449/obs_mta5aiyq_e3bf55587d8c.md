---
type: CommandRun
title: Attempted RAM breakdown via ps and launchctl
description: Diagnostic command to analyze memory usage and system services
resource: agentmemory://observation/obs_mta5aiyq_e3bf55587d8c
tags: ["macOS process management", "launchctl", "memory profiling", "ps command syntax", "commandrun"]
timestamp: 2026-08-26T13:44:08.829058+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 2
confidence: 1
---
# Summary

The user attempted to diagnose memory usage by sorting processes by memory consumption, but the command failed because the macOS version of `ps` has different syntax than GNU/Linux. System services were still successfully listed via `launchctl`.

## Facts
- The `ps` command failed due to an invalid option `--sort=-%mem` (macOS ps does not support GNU-style --sort).
- `launchctl list` successfully returned several system services, including multiple `mdworker` instances and `homebrew.mxcl.selenium-server`.
- System shows active Spotlight indexing (`mdworker`) and selenium-server running via Homebrew.

## Concepts
- macOS process management
- launchctl
- memory profiling
- ps command syntax

_Importance: 2 · Confidence: 1_
