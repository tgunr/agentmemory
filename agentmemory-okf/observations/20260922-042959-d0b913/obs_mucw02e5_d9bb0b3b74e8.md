---
type: CommandRun
title: Failed AX write verification test for Hermes app
description: Terminal command to run Swift Accessibility diagnostic script exited with error
resource: agentmemory://observation/obs_mucw02e5_d9bb0b3b74e8
tags: ["macOS Accessibility API (AXUIElement)", "AXPosition write", "AXSize write", "window permission diagnostics", "commandrun"]
timestamp: 2026-09-22T16:27:05.115826+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

A Swift diagnostic script was prepared to verify whether the Hermes app (PID 86074) permits Accessibility writes to window position and size attributes. The terminal command failed to execute with "Invalid command: expected string, got NoneType" and exit code -1, so the AX write test did not run and no results were obtained.

## Facts
- Swift script saved to /tmp/hermes-verify-axwrite.swift to test AXPosition and AXSize writes on PID 86074
- Command attempted to move window to (1700, 200) and resize to 1400x800
- Terminal execution failed: exit_code -1, error "Invalid command: expected string, got NoneType", status "error"
- No AX write test results were produced; diagnostic did not run
- Test intent: distinguish locked-size window (position works, size fails) from AX-write permission issue (both fail silently)

## Concepts
- macOS Accessibility API (AXUIElement)
- AXPosition write
- AXSize write
- window permission diagnostics

## Files
- `/tmp/hermes-verify-axwrite.swift`

_Importance: 5 · Confidence: 1_
