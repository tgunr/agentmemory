---
type: discovery
title: Tool Description: mcp__desktop_commander__start_process
description: Capabilities and workflow for local file analysis and process management
resource: agentmemory://observation/obs_mt7t13vn_d0a1a35cba88
tags: ["REPL (Read-Eval-Print Loop)", "Process-based file analysis", "ES modules", "macOS shell (zsh)", "mdfind (Spotlight)", "discovery"]
timestamp: 2026-08-24T22:25:21.632021+00:00
source: agentmemory
session_id: 20260824_172006_c367e4
importance: 7
confidence: 1
---
# Summary

The user discovered the specific technical requirements and preferred workflows for the desktop_commander tool. This is critical because using the wrong tool for local file analysis will result in failure, and specific syntax (like ES imports for Node.js) is required for successful execution.

## Facts
- The tool is the primary method for local file analysis (CSV, JSON, logs, etc.); the analysis tool cannot access local files directly.
- Recommended workflow for data analysis: start_process("python3 -i") -> interact_with_process() -> read_process_output().
- MacOS environment: uses zsh, brew, and 'mdfind' for fast file searching.
- Node.js usage requires ES import syntax (import) rather than require().
- Priority for code/calculations: 1. Python REPL, 2. Node.js REPL, 3. Node:local fallback.

## Concepts
- REPL (Read-Eval-Print Loop)
- Process-based file analysis
- ES modules
- macOS shell (zsh)
- mdfind (Spotlight)

_Importance: 7 · Confidence: 1_
