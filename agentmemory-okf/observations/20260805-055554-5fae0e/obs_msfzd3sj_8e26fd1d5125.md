---
type: Error
title: Terminal execution failed with embedded null byte
description: Command execution blocked by lifecycle_guard.py
resource: agentmemory://observation/obs_msfzd3sj_8e26fd1d5125
tags: ["embedded null byte", "lifecycle guard", "command injection prevention", "ValueError", "error"]
timestamp: 2026-08-05T11:05:06.159566+00:00
source: agentmemory
session_id: 20260805_055554_5fae0e
importance: 6
confidence: 1
---
# Summary

An attempt to run a diagnostic terminal command failed because the lifecycle guard mechanism encountered an embedded null byte while attempting to read or validate a referenced script path. This prevented the execution of checks for port 8787, python version, and bootstrap files.

## Facts
- Command failed with ValueError: embedded null byte
- Error originated in lifecycle_guard.py during script text verification
- The error occurred while checking for unsafe gateway actions in referenced scripts

## Concepts
- embedded null byte
- lifecycle guard
- command injection prevention
- ValueError

## Files
- `/Users/davec/.hermes/hermes-agent/cron/lifecycle_guard.py`
- `/Users/davec/.hermes/hermes-agent/tools/terminal_tool.py`

_Importance: 6 · Confidence: 1_
