---
type: Error
title: computer_use capture failed: cua-driver unavailable
description: Attempted Hermes screen capture in SOM mode
resource: agentmemory://observation/obs_mvwrgjsf_6c89d66480d6
tags: ["computer_use", "cua-driver", "Hermes", "screen capture", "dependency installation", "error"]
timestamp: 2026-10-31T18:55:01.930802+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 3
confidence: 1
---
# Summary

An attempted screen capture with the computer_use tool failed because the cua-driver backend could not set up its session. The failure includes a TaskGroup sub-exception and points to an installation or Python dependency as the likely cause.

## Facts
- Tool: computer_use; action: capture; app: Hermes; mode: som.
- Error: computer_use backend unavailable: cua-driver session setup failed: unhandled errors in a TaskGroup (1 sub-exception).
- Hint: if the cua-driver binary is missing, run `hermes computer-use install`; if a Python dependency is missing, the error shows the exact install command.

## Concepts
- computer_use
- cua-driver
- Hermes
- screen capture
- dependency installation

_Importance: 3 · Confidence: 1_
