---
type: FileRead
title: Read TUI entry point entry.tsx
description: ui-tui/src/entry.tsx — main TUI bootstrap
resource: agentmemory://observation/obs_mufdbax8_fabb0087c742
tags: ["TTY entry point", "terminal mode reset", "graceful exit cleanup", "GatewayClient bootstrap", "fileread"]
timestamp: 2026-09-24T10:07:15.206519+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 6
confidence: 1
---
# Summary

Read the TUI entry point to understand startup sequence and terminal cleanup logic. The file bootstraps the GatewayClient, configures memory monitoring and graceful exit, and contains important terminal-mode reset logic to prevent garbage input after crashes.

## Facts
- Shebang runs node with --max-old-space-size=8192 --expose-gc
- First import is ./lib/forceTruecolor.js to nudge chalk/supports-color before initialization
- Exits immediately with 'hermes-tui: no TTY' if process.stdin is not a TTY
- Calls resetTerminalModes() on startup to clear mouse/focus/paste modes left by crashed TUIs
- Registers process.on('exit') handler calling resetTerminalModes() via writeSync to fix #28419 garbage input issue
- Termux mode keeps prior output (writes newline); otherwise clears screen with ESC[2J ESC[H ESC[3J
- Creates and starts GatewayClient; wires setRpcErrorLogSink to gw.recordLog
- setupGracefulExit includes resetTerminalModes + gw.kill cleanup and onError handling for dead PTY (EIO/EPIPE) errors
- Output truncated around line 83

## Concepts
- TTY entry point
- terminal mode reset
- graceful exit cleanup
- GatewayClient bootstrap

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/entry.tsx`

_Importance: 6 · Confidence: 1_
