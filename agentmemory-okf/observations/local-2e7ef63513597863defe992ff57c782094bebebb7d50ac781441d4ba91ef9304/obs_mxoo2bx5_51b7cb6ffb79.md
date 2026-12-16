---
type: FileRead
title: Read admin edit bar script
description: Inspecting client-side admin injection logic
resource: agentmemory://observation/obs_mxoo2bx5_51b7cb6ffb79
tags: ["client-side admin injection", "cookie-based feature flagging", "DOM manipulation", "cross-origin credentials", "fileread"]
timestamp: 2026-12-15T12:17:14.969871+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 4
confidence: 1
---
# Summary

The file `live/edit-bar.js` is read to understand how the administrative interface is injected into static HTML pages. This is crucial for maintaining consistency between server-side PHP admin bars and client-side static page admin tools.

## Facts
- The script `live/edit-bar.js` provides an admin bar for static (non-PHP) pages.
- It relies on the existence of a `cc_admin_hint` cookie to trigger execution.
- It fetches authorization status from `/admin/status.php` using `credentials: 'same-origin'`.
- The script uses a mapping (`TITLES` and `BY_PATH`) to identify the current page section based on `data-section` or `location.pathname`.
- It injects a fixed top bar with a high z-index (2147483000) and adds 48px padding to the body.

## Concepts
- client-side admin injection
- cookie-based feature flagging
- DOM manipulation
- cross-origin credentials

## Files
- `live/edit-bar.js`

_Importance: 4 · Confidence: 1_
