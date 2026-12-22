---
type: file_write
title: Write Amazon access error classes with exit codes
description: Wrote typed failure exceptions for Amazon integration at errors.py
resource: agentmemory://observation/obs_mxuejtjs_1b0265d95218
tags: ["exception hierarchy", "exit codes", "Amazon access errors", "typed failures", "file_write"]
timestamp: 2026-12-19T12:37:31.864444+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 5
confidence: 1
---
# Summary

A Python module defining a typed exception hierarchy for Amazon access failures was written. Each exception carries an exit code matching the CLI contract in DESIGN.md section 9, enabling consistent error handling and exit code propagation across the integration.

## Facts
- Tool: write_file, duration_ms: 117, status: ok, bytes_written: 2942
- Path: /home/davec/.hermes/kanban/workspaces/t_f40bd249/amazon-access/src/amazon_access/errors.py
- Base class AmazonAccessError with exit_code = 1
- Exit codes: 2 disabled, 3 auth, 4 secret-store, 5 busy, 6 refusal, 7 layout, 8 unknown order state
- RefusedError subclasses include PriceChanged, CapExceeded, AddressNotAllowed, PaymentMismatch, DuplicateOrder, TokenInvalid, TokenExpired, TokenReused, SummaryIncomplete, AuditWriteError
- Lint status: ok, verified: true

## Concepts
- exception hierarchy
- exit codes
- Amazon access errors
- typed failures

## Files
- `/home/davec/.hermes/kanban/workspaces/t_f40bd249/amazon-access/src/amazon_access/errors.py`

_Importance: 5 · Confidence: 1_
