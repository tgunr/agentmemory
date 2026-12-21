---
type: CommandRun
title: cua-driver permissions help output retrieved
description: Ran cua-driver permissions --help via desktop_commander start_process
resource: agentmemory://observation/obs_mt7hp1sm_a5dd59021e43
tags: ["cua-driver permissions", "computer-use automation driver", "macOS Accessibility permissions", "macOS Screen Recording permissions", "Tahoe direct-capture consent", "commandrun"]
timestamp: 2026-08-24T17:08:03.284839+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 5
confidence: 1
---
# Summary

The agent invoked cua-driver permissions --help to inspect the permissions subcommand. The output revealed the driver's version, full subcommand list, and detailed macOS permissions workflow for Accessibility and Screen Recording, including the distinction between read-only status checks and the grant flow that triggers system dialogs.

## Facts
- cua-driver version 0.21.0 — cross-platform computer-use automation driver
- Binary located at /Users/davec/.local/bin/cua-driver
- Process started with PID 404 under /bin/zsh
- Subcommands include: mcp, list-tools, describe, call, serve, stop, revoke, status, config, telemetry, recording, update, check-update, doctor, diagnose, permissions, autostart, skills, manifest, channel, cursor-theme, sessions, history
- permissions status reports Accessibility + Screen Recording status read-only via daemon (identity com.trycua.driver)
- permissions grant launches CuaDriver via LaunchServices to request Accessibility, Screen Recording, and Tahoe direct-capture consent, then verifies live capture

## Concepts
- cua-driver permissions
- computer-use automation driver
- macOS Accessibility permissions
- macOS Screen Recording permissions
- Tahoe direct-capture consent

## Files
- `/Users/davec/.local/bin/cua-driver`

_Importance: 5 · Confidence: 1_
