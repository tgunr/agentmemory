---
type: Error
title: Computer use backend unavailable: cua-driver session setup failed
description: post_tool_call hook for computer_use list_apps action
resource: agentmemory://observation/obs_mv2omlk1_a7e7b0c32483
tags: ["computer_use", "cua-driver", "backend unavailable", "hermes computer-use install", "error"]
timestamp: 2026-10-10T17:42:40.031158+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 5
confidence: 1
---
# Summary

The computer_use tool failed to list applications because the cua-driver backend could not initialize a session. The error indicates either a missing cua-driver binary or a missing Python dependency, with specific remediation hints provided in the output.

## Facts
- Tool computer_use returned an error when executing the list_apps action
- Error message: computer_use backend unavailable: cua-driver session setup failed: unhandled errors in a TaskGroup (1 sub-exception)
- Suggested fix if cua-driver binary is missing: run `hermes computer-use install`
- Suggested fix if Python dependency is missing: install the dependency shown in the error

## Concepts
- computer_use
- cua-driver
- backend unavailable
- hermes computer-use install

_Importance: 5 · Confidence: 1_
