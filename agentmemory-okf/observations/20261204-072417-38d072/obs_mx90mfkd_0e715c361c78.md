---
type: discovery
title: Skill Discovery: shell-command-patterns
description: Workflow for handling terminal limitations and security
resource: agentmemory://observation/obs_mx90mfkd_0e715c361c78
tags: ["shell command patterns", "hardline blocklist", "non-interactive shell", "shell environment isolation", "command parser limit", "discovery"]
timestamp: 2026-12-04T13:24:29.389826+00:00
source: agentmemory
session_id: 20261204_072417_38d072
importance: 7
confidence: 1
---
# Summary

Discovered a specialized skill pattern for shell execution. It provides a specific recovery mechanism for command parser limits and strict rules for preventing side-effects from user shell environments (RC files/aliases) during diagnostics.

## Facts
- The terminal tool has a "hardline" blocklist for oversized or malformed inline payloads (heredocs, giant one-liners).
- Recovery for blocked commands involves writing the script to a file and executing it via `bash /path/to/file`.
- Blocked scripts are cached at `/Users/davec/.hermes/cache/blocked-scripts/`.
- Diagnostic scripts must run in non-interactive shells (`sh` or `bash`) to avoid inheriting user aliases or RC file side-effects.
- Shell variables do not persist between separate `terminal` tool calls.

## Concepts
- shell command patterns
- hardline blocklist
- non-interactive shell
- shell environment isolation
- command parser limit

## Files
- `/Users/davec/.hermes/cache/blocked-scripts/`

_Importance: 7 · Confidence: 1_
