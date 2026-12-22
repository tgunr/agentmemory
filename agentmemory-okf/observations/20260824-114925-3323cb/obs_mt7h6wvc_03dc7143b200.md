---
type: discovery
title: mcp__desktop_commander__start_process tool description for macOS file analysis
description: Post-tool-call observation of terminal process tool capabilities
resource: agentmemory://observation/obs_mt7h6wvc_03dc7143b200
tags: ["terminal process management", "local file analysis", "pandas data analysis", "macOS command line", "REPL workflow", "mdfind Spotlight search", "discovery"]
timestamp: 2026-08-24T16:53:57.093438+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 5
confidence: 1
---
# Summary

The agent retrieved the description of mcp__desktop_commander__start_process, which governs how terminal processes are started for local file work on macOS. It establishes that processes—not analysis tools—must be used for CSV, JSON, logs, and other local files, with python3 -i and pandas as the preferred analysis pattern. The output also documents macOS-specific constraints including Homebrew, python3 naming, SIP, mdfind, and process state detection.

## Facts
- mcp__desktop_commander__start_process is the primary tool for local file analysis on macOS; analysis/REPL tools cannot access local files
- Default shell is zsh; package manager is brew (Homebrew); Python 3 may be invoked as python3 rather than python
- GNU tools may have different names on macOS (e.g., gsed instead of sed); System Integrity Protection may block some operations
- Recommended workflow: start_process("python3 -i"), then interact_with_process to import pandas and read CSVs via absolute paths
- Alternatives include node -i for JSON processing and node:local for stateless Node.js with ES import syntax
- Quick shell patterns: cut -d',' -f1 file.csv | sort | uniq -c, wc -l, head -10 for CSV preview and line counting
- Use mdfind (Spotlight) for fastest exact filename searches; use open command to open files/applications
- Binary files (PDF, Excel, Word, archives, databases) require appropriate libraries or command-line utilities
- Smart detection identifies REPL prompts, process completion, and running states to prevent unnecessary waiting

## Concepts
- terminal process management
- local file analysis
- pandas data analysis
- macOS command line
- REPL workflow
- mdfind Spotlight search

_Importance: 5 · Confidence: 1_
