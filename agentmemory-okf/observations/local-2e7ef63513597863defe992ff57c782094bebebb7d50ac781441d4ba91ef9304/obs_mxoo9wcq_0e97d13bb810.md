---
type: FileRead
title: Read actions-popup.js
description: Inspecting reveal logic in actions-popup.js
resource: agentmemory://observation/obs_mxoo9wcq_0e97d13bb810
tags: ["API endpoint discovery", "fallback pattern", "JSON POST request", "Finder integration", "fileread"]
timestamp: 2026-12-15T12:23:08.042794+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 3
confidence: 1
---
# Summary

The user read a portion of `actions-popup.js` to understand how the "Reveal in Finder" functionality is implemented. The code shows a fallback mechanism between a local utility and a network-based endpoint.

## Facts
- The file contains a function `revealViaEndpoint(item)` that performs a POST request to a reveal endpoint.
- The endpoint is determined by `window.CC_REVEAL_ENDPOINT`, `window.CcRevealInFinder.endpoint`, or `DEFAULT_REVEAL_ENDPOINT`.
- The request includes a custom header `X-CC-Reveal: 1` and sends a JSON body containing item details like id, name, path, and category.
- `runRevealInFinder(item)` attempts to use a utility from `findRevealUtility()` before falling back to the endpoint method.

## Concepts
- API endpoint discovery
- fallback pattern
- JSON POST request
- Finder integration

## Files
- `actions-popup.js`

_Importance: 3 · Confidence: 1_
