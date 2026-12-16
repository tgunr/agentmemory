---
type: file_edit
title: Update revealViaEndpoint logic in actions-popup.js
description: Enhance endpoint resolution and payload structure
resource: agentmemory://observation/obs_mxoo9tak_e252148cdbae
tags: ["endpoint discovery", "API payload expansion", "HTTP POST", "JavaScript fetch", "file_edit"]
timestamp: 2026-12-15T12:23:04.076130+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 5
confidence: 1
---
# Summary

The revealViaEndpoint function was refactored to support more robust endpoint discovery and a more comprehensive data payload. This change enables better integration with the local reveal-in-finder helper service.

## Facts
- Endpoint resolution now checks window.CcRevealInFinder.endpoint as a fallback.
- Added 'relPath' and 'source' fields to the POST request body.
- Updated header to include 'X-CC-Reveal': '1'.
- Improved response validation to check for data.status === 'ok'.
- Updated failMessage to suggest running 'reveal-in-finder --serve'.

## Concepts
- endpoint discovery
- API payload expansion
- HTTP POST
- JavaScript fetch

## Files
- `actions-popup.js`

_Importance: 5 · Confidence: 1_
