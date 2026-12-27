---
type: CommandRun
title: Node.js XHR diagnostic failed: XMLHttpRequest undefined
description: Terminal test of XMLHttpRequest availability against a local HTTP endpoint
resource: agentmemory://observation/obs_mxud9m4p_fa77ef28891b
tags: ["Node.js", "XMLHttpRequest", "HTTP request testing", "ReferenceError", "runtime global availability", "commandrun"]
timestamp: 2026-12-19T12:01:36.073109+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 3
confidence: 1
---
# Summary

The agent used a terminal command to create and run a Node.js diagnostic for browser-style XMLHttpRequest networking. The failure occurred at XMLHttpRequest construction, so no HTTP request was attempted and the local endpoint was not reached. This shows the runtime does not provide XMLHttpRequest as a global, so a different HTTP client would be needed for such a test.

## Facts
- Created /tmp/xhrcheck.js as a Node.js script that constructs XMLHttpRequest and sends a JSON POST to http://127.0.0.1:9/v1/runs with payload input "x".
- The script set a 500 ms timeout and handlers for onerror, ontimeout, and onload.
- Running node xhrcheck.js failed before any request with ReferenceError: XMLHttpRequest is not defined at /tmp/xhrcheck.js:1.
- The tool reported status ok, error_message null, and exit_code 0, while output contained the ReferenceError; the command was piped through head -5.

## Concepts
- Node.js
- XMLHttpRequest
- HTTP request testing
- ReferenceError
- runtime global availability

## Files
- `/tmp/xhrcheck.js`

_Importance: 3 · Confidence: 1_
