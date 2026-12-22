---
type: file_write
title: CLI error hierarchy written to errors.py
description: Error classes with exit codes from DESIGN.md section 9
resource: agentmemory://observation/obs_mxuenn3i_79ffeb54a7ca
tags: ["error hierarchy", "exit codes", "exception classes", "CLI error handling", "file_write"]
timestamp: 2026-12-19T12:40:30.126716+00:00
source: agentmemory
session_id: local-8e515e798b966dfb409efc00c88a1d094f575fbd671a2d00cdc3f55d0d059a1e
importance: 5
confidence: 1
---
# Summary

A Python module defining a CLI error hierarchy was written so every failure maps to a specific exception class with a stable exit code, letting the entry point avoid guessing exit codes from exception types.

## Facts
- File path: /home/davec/.hermes/kanban/workspaces/t_e9953b8d/amazon-access/src/amazon_access/errors.py
- Bytes written: 2062; lint status: ok
- Base class AmazonToolError(code="error", exit_code=1) carries message, optional screenshot, and details dict; to_dict() serializes to {"error": {...}}
- Defined subclasses: ConfigError(1), DisabledError(2), AuthError(3) with SessionExpiredError/challenge-required/account-locked/region-mismatch, SecretStoreError(4), BusyError(5), ReadOnlyViolation(6) and NavigationBudgetExceeded(6), LayoutChangedError/OrderNotFoundError/PageLoadError(7), UnknownOrderState(8)

## Concepts
- error hierarchy
- exit codes
- exception classes
- CLI error handling

## Files
- `/home/davec/.hermes/kanban/workspaces/t_e9953b8d/amazon-access/src/amazon_access/errors.py`

_Importance: 5 · Confidence: 1_
