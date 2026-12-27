---
type: file_write
title: Write offline smoke test suite for Hermes PopClip extension
description: tools/smoke-test.js
resource: agentmemory://observation/obs_mxudl80i_520492ce9ba8
tags: ["Node.js offline test suite", "PopClip extension testing", "stubbed PopClip globals", "fake axios transport", "Module._load module replacement", "file_write"]
timestamp: 2026-12-19T12:10:37.650809+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 5
confidence: 1
---
# Summary

Wrote a comprehensive offline test suite for the Hermes PopClip extension that runs entirely in Node without macOS or PopClip. The suite verifies request building, error mapping, retry rules, end-to-end entry point behavior with stubbed globals and a fake axios transport, and can optionally hit a mock Hermes endpoint. This matters because it enables CI/testing of the extension logic in environments where PopClip is unavailable.

## Facts
- Created tools/smoke-test.js, a Node.js offline test suite requiring no macOS or PopClip
- Three test layers: unit tests of lib/hermes-client.js against fake transports; E2E tests of hermes.js with stubbed PopClip globals and fake axios module; optional live test against mock Hermes endpoint via tools/mock-hermes.js when MOCK_HERMES_URL is set
- fakeTransport records axios calls and replays scripted outcomes, supporting Error instances and functions
- runEntry stubs global.pasteboard, global.popclip (showText, showSuccess, showFailure, pasteText, copyText, settingsRequiredError, signInRequiredError), and global.print
- Bundled axios module is replaced via Module._load override for each test run
- Tests cover selection and clipboard-only invocation, success path, and every documented failure

## Concepts
- Node.js offline test suite
- PopClip extension testing
- stubbed PopClip globals
- fake axios transport
- Module._load module replacement

## Files
- `tools/smoke-test.js`

_Importance: 5 · Confidence: 1_
