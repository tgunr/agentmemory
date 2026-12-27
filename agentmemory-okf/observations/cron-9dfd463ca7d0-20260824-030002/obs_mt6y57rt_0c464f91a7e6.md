---
type: discovery
title: mcp__desktop_commander__start_process tool capability description
description: macOS terminal process for local file analysis and data processing
resource: agentmemory://observation/obs_mt6y57rt_0c464f91a7e6
tags: ["terminal process management", "macOS file analysis", "pandas data analysis", "REPL interaction", "interact_with_process", "mdfind", "Homebrew", "discovery"]
timestamp: 2026-08-24T08:00:45.207448+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20260824_030002
importance: 5
confidence: 1
---
# Summary

The tool_describe hook returned the capability description for mcp__desktop_commander__start_process, revealing it is the primary mechanism for local file analysis on macOS. It mandates using terminal processes with interact_with_process rather than analysis tools for CSV, JSON, and log files, and outlines a Python REPL-based workflow using pandas. The description also includes macOS-specific constraints around Homebrew, SIP, GNU tool naming, and process state detection.

## Facts
- Tool name: mcp__desktop_commander__start_process
- Starts new terminal process with intelligent state detection on macOS (default shell: zsh)
- Only correct tool for analyzing local files (CSV, JSON, logs); analysis/REPL tools cannot access local files
- macOS package manager: brew (Homebrew); Python 3 may be 'python3' not 'python'; GNU tools may differ (e.g., gsed)
- System Integrity Protection (SIP) may block certain operations; use 'open' command to open files/applications
- Fastest file search: mdfind (Spotlight) for exact filename searches
- Required local file workflow: start_process("python3 -i") → interact_with_process for pandas imports → read CSV → print(df.describe())
- Process priority: 1. python3 -i, 2. node -i, 3. node:local, 4. interact_with_process(), 5. read_process_output()
- Node.js requires ES import syntax, not require()
- Detected process states: waiting for input, finished execution, running
- Binary formats supported via process tools: PDF, Excel, Word, archives, databases

## Concepts
- terminal process management
- macOS file analysis
- pandas data analysis
- REPL interaction
- interact_with_process
- mdfind
- Homebrew

_Importance: 5 · Confidence: 1_
