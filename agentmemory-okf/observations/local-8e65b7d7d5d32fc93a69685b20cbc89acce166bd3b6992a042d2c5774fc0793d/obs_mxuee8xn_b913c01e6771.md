---
type: FileRead
title: Smoke test file for Hermes PopClip extension read
description: Offline test suite with unit, end-to-end, and mock endpoint tests
resource: agentmemory://observation/obs_mxuee8xn_b913c01e6771
tags: ["smoke testing", "PopClip extension", "Node.js test suite", "fake transport", "stubbed globals", "fileread"]
timestamp: 2026-12-19T12:33:11.867233+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 4
confidence: 1
---
# Summary

The smoke-test.js file was read successfully. It contains an offline test suite for the Hermes PopClip extension with three testing layers: unit tests for the Hermes client library, end-to-end tests of the entry point with stubbed PopClip globals and fake axios, and optional live tests against a mock Hermes endpoint. This matters because it defines how the extension's request building, error mapping, and retry rules are validated without requiring macOS or PopClip.

## Facts
- Read file: /home/davec/.hermes/kanban/workspaces/t_cfb53eb2/tools/smoke-test.js
- Test suite has three layers: unit tests of lib/hermes-client.js, end-to-end tests of hermes.js, live test against mock Hermes endpoint
- Uses fakeTransport to record calls and replay scripted outcomes, with httpError helper for simulating failures
- runEntry function evaluates hermes.js source with stubbed PopClip globals (pasteboard, popclip.input, popclip.options)
- Supports live tests via Node's fetch against mock Hermes endpoint when MOCK_HERMES_URL is set

## Concepts
- smoke testing
- PopClip extension
- Node.js test suite
- fake transport
- stubbed globals

## Files
- `/home/davec/.hermes/kanban/workspaces/t_cfb53eb2/tools/smoke-test.js`

_Importance: 4 · Confidence: 1_
