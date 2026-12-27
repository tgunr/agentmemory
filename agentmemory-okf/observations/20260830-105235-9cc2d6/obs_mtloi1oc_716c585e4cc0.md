---
type: Error
title: Terminal PTY command rejected without background=true
description: Attempting a hermes chat one-shot TUI test in /tmp
resource: agentmemory://observation/obs_mtloi1oc_716c585e4cc0
tags: ["terminal PTY", "background process requirement", "Hermes chat CLI", "process write/submit actions", "error"]
timestamp: 2026-09-03T15:27:20.314520+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 2
confidence: 1
---
# Summary

A terminal command tried to test hermes chat in one-shot TUI mode under a PTY, but the tool rejected the call because PTY usage requires a background process. The error specifies retrying with background=true and interacting through process write and submit actions.

## Facts
- The terminal tool was called with pty=true but background was not set.
- The tool returned an error stating pty requires background=true.
- The error says a PTY session must be interacted with via process(action='write'/'submit') using a tracked background process.
- The suggested retry is terminal(command=..., background=true, pty=true).
- The intended command ran in /tmp with timeout 30 and targeted hermes chat -q "Reply with exactly: pong" --oneshot --tui.

## Concepts
- terminal PTY
- background process requirement
- Hermes chat CLI
- process write/submit actions

_Importance: 2 · Confidence: 1_
