---
type: Error
title: computer_use capture failed: cua-driver session setup error
description: Attempting accessibility-mode capture of the Hermes app; computer_use backend unavailable.
resource: agentmemory://observation/obs_mv2qecx8_4cc1de71965a
tags: ["computer_use", "cua-driver", "accessibility API", "AX mode", "TaskGroup error", "hermes computer-use install", "error"]
timestamp: 2026-10-10T18:32:14.823652+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 4
confidence: 1
---
# Summary

An attempt to capture the Hermes application using accessibility (ax) mode failed because the cua-driver backend could not set up a session. This blocks computer-use capture until the driver or required Python dependency is installed and configured.

## Facts
- computer_use action=capture with app=Hermes and mode=ax failed.
- Error: computer_use backend unavailable: cua-driver session setup failed: unhandled errors in a TaskGroup (1 sub-exception).
- Hint: if the cua-driver binary is missing, run `hermes computer-use install`; if a Python dependency is missing, the error includes the exact install command.

## Concepts
- computer_use
- cua-driver
- accessibility API
- AX mode
- TaskGroup error
- hermes computer-use install

_Importance: 4 · Confidence: 1_
