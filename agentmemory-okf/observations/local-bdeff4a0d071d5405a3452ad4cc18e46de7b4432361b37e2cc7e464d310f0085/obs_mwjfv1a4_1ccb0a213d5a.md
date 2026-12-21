---
type: Error
title: PrusaSlicer screen capture failed: cua-driver unavailable
description: computer_use capture action returned a backend setup error
resource: agentmemory://observation/obs_mwjfv1a4_1ccb0a213d5a
tags: ["computer_use", "cua-driver", "PrusaSlicer", "screen capture", "TaskGroup error", "dependency installation", "error"]
timestamp: 2026-11-16T15:49:04.403317+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 3
confidence: 1
---
# Summary

A computer_use capture request for PrusaSlicer in som mode failed because the cua-driver backend could not establish a session. The reported TaskGroup error with one sub-exception indicates an environment or dependency problem that prevents screen capture.

## Facts
- A computer_use capture request for PrusaSlicer in som mode failed.
- The backend was unavailable because cua-driver session setup failed with unhandled errors in a TaskGroup and 1 sub-exception.
- The hint says to run hermes computer-use install if the cua-driver binary is missing, and that a missing Python dependency error should show the exact install command.

## Concepts
- computer_use
- cua-driver
- PrusaSlicer
- screen capture
- TaskGroup error
- dependency installation

_Importance: 3 · Confidence: 1_
