---
type: file_write
title: Wrote bang shell gateway test file
description: Created test_bang_gateway.py for !command shell mode over the gateway
resource: agentmemory://observation/obs_muokkg68_3bded9c348b0
tags: ["bang shell mode", "gateway synthetic turn streaming", "Pyright attribute access diagnostics", "file_write"]
timestamp: 2026-09-30T20:40:14.812768+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

A test file was written for the gateway's bang shell mode feature, which intercepts leading ! submissions to run shell commands directly without invoking the model or writing to the durable transcript. The file contains tests verifying synthetic turn emission, delta streaming, and exit code reporting. LSP diagnostics flag handle_request attribute access issues in tui_gateway.server.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_bang_gateway.py
- 5805 bytes written, directories created, verified true
- Tests cover bang command execution without model invocation, synthetic message.start/delta/complete streaming, no durable transcript rows, exit code reporting, and deltas streaming
- LSP Pyright errors: handle_request is not a known attribute of module tui_gateway.server at lines 21, 40, 75, 88, 102, 113, 128

## Concepts
- bang shell mode
- gateway synthetic turn streaming
- Pyright attribute access diagnostics

## Files
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_bang_gateway.py`

_Importance: 5 · Confidence: 1_
