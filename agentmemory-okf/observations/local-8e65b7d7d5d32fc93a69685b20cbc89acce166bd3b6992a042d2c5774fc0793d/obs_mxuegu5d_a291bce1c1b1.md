---
type: FileRead
title: Read e2e-matrix.js end-to-end PopClip test suite
description: Hermes PopClip extension test harness that runs the real entry point against a mock Hermes server
resource: agentmemory://observation/obs_mxuegu5d_a291bce1c1b1
tags: ["PopClip extension", "end-to-end testing", "mock HTTP server", "Node fetch", "axios-like transport", "stubbed globals", "fileread"]
timestamp: 2026-12-19T12:35:12.673584+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 3
confidence: 1
---
# Summary

The agent read the end-to-end test harness for the Hermes PopClip extension to understand how its real entry point is exercised over HTTP. The harness stubs PopClip globals but uses a genuine fetch transport and mock server, covering payload contracts, duplicate-send behavior, and error surfacing. This establishes how integration regressions in network behavior would be detected.

## Facts
- tools/e2e-matrix.js is an end-to-end test matrix for the Hermes PopClip extension.
- It runs the real entry point Hermes.popclipext/hermes.js with stubbed PopClip globals (global.pasteboard and global.popclip) and a real HTTP transport built on Node fetch against the mock Hermes server.
- Usage is: start python3 tools/mock_hermes.py 8643, set MOCK_HERMES_URL=http://127.0.0.1:8643, then run node tools/e2e-matrix.js; exit code 0 means every case passed.
- DOWN_URL defaults to http://127.0.0.1:9 for connection-down scenarios.
- The fetchTransport mimics axios: it honors config.timeout using AbortSignal.timeout and maps TimeoutError/AbortError to ECONNABORTED and other fetch failures to ERR_NETWORK with a cause.
- Non-2xx responses throw errors carrying a response object with status, data, and headers.
- Entry settings exercised include endpoint, apiKey, conversation, mode "send", replyDisplay "bar", clipboardFallback true, stripWhitespace true, and model.

## Concepts
- PopClip extension
- end-to-end testing
- mock HTTP server
- Node fetch
- axios-like transport
- stubbed globals

## Files
- `tools/e2e-matrix.js`
- `Hermes.popclipext/hermes.js`
- `Hermes.popclipext/lib/hermes-client.js`
- `tools/mock_hermes.py`

_Importance: 3 · Confidence: 1_
