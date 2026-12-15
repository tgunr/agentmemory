---
type: discovery
title: Tool Discovery: Desktop Commander start_process
description: Capability description for mcp__desktop_commander__start_process
resource: agentmemory://observation/obs_mvl1f27o_fc9985f6584f
tags: ["terminal process management", "REPL detection", "macOS shell environments", "intelligent state detection", "discovery"]
timestamp: 2026-10-23T14:00:34.545442+00:00
source: agentmemory
session_id: local-af505ef9ec2cd91bc1d1d8bc394e081f1da28f1ebe13c6e29491d70c50c6225c
importance: 5
confidence: 1
---
# Summary

The agent discovered the capabilities of the 'mcp__desktop_commander__start_process' tool. This tool is essential for executing shell commands, managing interactive sessions, and performing programmatic file analysis on the host macOS system.

## Facts
- Tool allows starting terminal processes on a macOS device using /bin/zsh by default.
- Supports interactive REPLs (Python, Node.js) and one-shot shell commands.
- Features smart detection for REPL prompts ($ , >>>, >) and process completion.
- Provides detailed timing info via verbose_timing parameter including exit reasons.
- Environment specificities: Homebrew (brew), python3, gsed, and mdfind (Spotlight) are noted.

## Concepts
- terminal process management
- REPL detection
- macOS shell environments
- intelligent state detection

_Importance: 5 · Confidence: 1_
