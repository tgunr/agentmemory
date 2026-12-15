---
type: discovery
title: Tool Discovery: mcp__desktop_commander__start_process
description: Capabilities and workflow for local file analysis and process management
resource: agentmemory://observation/obs_mt6yr92h_53a5ee0de179
tags: ["terminal process management", "Python REPL", "Node.js ES modules", "data analysis workflow", "macOS terminal commands", "discovery"]
timestamp: 2026-08-24T08:17:53.317246+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260824_031708
importance: 7
confidence: 1
---
# Summary

Discovered the documentation for the desktop commander process tool. It establishes a critical requirement that all local file operations must be performed via terminal processes (like a Python REPL) rather than the analysis/REPL tool.

## Facts
- The tool is the primary mechanism for analyzing local files (CSV, JSON, logs, etc.).
- The analysis tool cannot access local files directly and will fail if used instead of processes.
- Recommended workflow for data analysis: start_process("python3 -i") -> interact_with_process() -> read_process_output().
- MacOS specific: uses zsh, brew, and mdfind for fast searches.
- Node.js fallback requires ES import syntax (import) rather than require().

## Concepts
- terminal process management
- Python REPL
- Node.js ES modules
- data analysis workflow
- macOS terminal commands

_Importance: 7 · Confidence: 1_
