---
type: Search
title: Search for sandbox warning handling in main.js
description: Located DOM reference and toggle logic for sandbox warning banner
resource: agentmemory://observation/obs_muptsj0r_09f9854c1ee3
tags: ["sandbox warning UI", "DOM class toggling", "frontend response handling", "search"]
timestamp: 2026-10-01T17:46:14.470841+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

A search in the frontend main.js revealed how the sandbox warning UI is implemented. The DOM element with id 'sandbox-warning' is captured at line 69 and shown/hidden by toggling the 'hidden' CSS class based on a `data.sandbox` boolean at lines 899-902. This indicates the server response carries a sandbox flag that drives the warning banner display.

## Facts
- Search pattern "showSandboxWarning|sandbox" in /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/static/main.js returned 4 matches
- Line 69: `const sandboxWarning = document.getElementById('sandbox-warning');`
- Line 899: conditional `if (data.sandbox) {` checks a sandbox flag in response data
- Line 900: `sandboxWarning.classList.remove('hidden')` shows the warning
- Line 902: `sandboxWarning.classList.add('hidden')` hides the warning in the else branch
- No function named showSandboxWarning was found; logic is inline using a CSS 'hidden' class toggle

## Concepts
- sandbox warning UI
- DOM class toggling
- frontend response handling

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/static/main.js`

_Importance: 3 · Confidence: 1_
