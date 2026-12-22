---
type: file_write
title: Hermes PopClip offline smoke test created
description: Node.js test exercising hermes.js with stubbed PopClip globals
resource: agentmemory://observation/obs_mxuc1ifh_f7617d5b8b3d
tags: ["PopClip extension", "Node.js smoke test", "stubbed globals", "endpoint normalization", "API key validation", "file_write"]
timestamp: 2026-12-19T11:27:18.413285+00:00
source: agentmemory
session_id: local-00ccf84c335c67ad55ce1895147573a4337d30fde9ac02ae31bcf2d13509d643
importance: 5
confidence: 1
---
# Summary

An offline smoke test was written to validate the Hermes PopClip scaffold's hermes.js entry point in Node without macOS. It stubs PopClip globals and verifies input resolution, endpoint normalization, clipboard fallback, and settings validation across seven cases.

## Facts
- Test runs the real hermes.js entry point with stubbed global.pasteboard, global.popclip, and global.print
- Test case 1: selection sent to /v1/runs, trailing slash normalized from endpoint, API key not printed
- Test case 2: clipboard fallback used when no selection is present
- Test case 3: clipboardFallback=false with no selection throws "Nothing selected"
- Test case 4: empty selection and empty clipboard throws "Nothing selected and the clipboard is empty"
- Test case 5: missing API key produces settings error with message "Hermes: set the API key in the extension settings"
- Test case 6: http to named host (hermes.local) rejected as settings error; numeric IP allowed
- Test case 7: invalid URL produces settings error (content truncated)

## Concepts
- PopClip extension
- Node.js smoke test
- stubbed globals
- endpoint normalization
- API key validation

## Files
- `Hermes.popclipext/hermes.js`

_Importance: 5 · Confidence: 1_
