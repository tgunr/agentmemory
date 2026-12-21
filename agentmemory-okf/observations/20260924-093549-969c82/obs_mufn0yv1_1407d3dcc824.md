---
type: Error
title: PTY terminal call rejected: requires background=true
description: sudo fm license invocation failed before execution
resource: agentmemory://observation/obs_mufn0yv1_1407d3dcc824
tags: ["PTY session", "background process", "terminal tool invocation", "sudo fm license", "error"]
timestamp: 2026-09-24T14:39:09.177432+00:00
source: agentmemory
session_id: 20260924_093549_969c82
importance: 2
confidence: 1
---
# Summary

The agent tried to run "sudo fm license" in a PTY foreground terminal session, but the terminal tool rejected the call because PTY sessions must be launched as tracked background processes. The command must be re-issued with background=true and pty=true, then interacted with via process write/submit actions.

## Facts
- Command attempted: sudo fm license with pty: true and timeout: 30
- Error: "pty requires background=true (a PTY session is interacted with via process(action='write'/'submit'), which needs a tracked background process)."
- Remediation given: retry as terminal(command=..., background=true, pty=true)
- The command never ran; no license output was produced

## Concepts
- PTY session
- background process
- terminal tool invocation
- sudo fm license

_Importance: 2 · Confidence: 1_
