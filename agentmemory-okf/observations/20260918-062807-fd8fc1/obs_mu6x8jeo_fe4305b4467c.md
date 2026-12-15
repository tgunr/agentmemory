---
type: FileRead
title: Examine UTF-8 regression tests
description: Reading test_subprocess_encoding.py for encoding hardening details
resource: agentmemory://observation/obs_mu6x8jeo_fe4305b4467c
tags: ["UTF-8 encoding hardening", "subprocess encoding", "UnicodeDecodeError prevention", "regression testing", "fileread"]
timestamp: 2026-09-18T12:15:02.972786+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 5
confidence: 1
---
# Summary

The agent inspected the regression tests for subprocess encoding handling. These tests ensure that the TUI gateway correctly enforces UTF-8 with error replacement to prevent crashes when child processes emit invalid bytes.

## Facts
- The test file validates UTF-8 encoding hardening (PR #53137) in tui_gateway/server.py.
- The fix prevents UnicodeDecodeError on Windows systems with non-UTF-8 locales (e.g., GBK) by using encoding="utf-8" and errors="replace".
- Tests specifically target _SlashWorker.Popen and cli.exec subprocess calls.

## Concepts
- UTF-8 encoding hardening
- subprocess encoding
- UnicodeDecodeError prevention
- regression testing

## Files
- `~/.hermes/hermes-agent/tests/tui_gateway/test_subprocess_encoding.py`

_Importance: 5 · Confidence: 1_
