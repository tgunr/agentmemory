---
type: discovery
title: Root cause analysis: "Reveal in Finder" failure
description: Investigation into why the admin action fails to open files in Finder
resource: agentmemory://observation/obs_mxq9osc8_826d1b66b240
tags: ["loopback helper", "CORS origin allow-list", "Python ThreadingHTTPServer", "client-side action handler", "macOS Finder integration", "discovery"]
timestamp: 2026-12-16T15:10:20.792971+00:00
source: agentmemory
session_id: local-7675130b7bcd84e76742f9a7dd10353bc6312d152a5c2493b053b99b291d9d51
importance: 7
confidence: 1
---
# Summary

The "Reveal in Finder" feature is broken because the browser attempts to contact a local Python helper on the user's machine (127.0.0.1) that is either not running or lacks the necessary configuration/logic to handle category-based selections. The architecture relies on a Mac-side helper rather than the web server itself.

## Facts
- The "Reveal in Finder" action POSTs to a loopback helper at 127.0.0.1:8765.
- The helper is not running on the client browser Mac (pro.local).
- The existing helper on the agent Mac (mini.local) rejects category-card selections with HTTP 400.
- PHP backend (admin/designs-paths.php) is a guarded no-op for this action on Linux.
- The Python helper uses subprocess.run(['open','-R',path]) to trigger Finder.

## Concepts
- loopback helper
- CORS origin allow-list
- Python ThreadingHTTPServer
- client-side action handler
- macOS Finder integration

## Files
- `admin/actions-popup.js`
- `admin/reveal-in-finder.js`
- `admin/designs-paths.php`
- `admin/design-selection.js`
- `admin/cat-selection.js`
- `admin-lib.php`
- `admin/edit-bar.js`

_Importance: 7 · Confidence: 1_
