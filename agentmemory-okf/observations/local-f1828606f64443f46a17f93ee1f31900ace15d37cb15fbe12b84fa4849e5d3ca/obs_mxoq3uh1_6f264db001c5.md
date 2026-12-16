---
type: FileRead
title: Read reveal-in-finder.js via SSH
description: Inspecting the client-side bridge for macOS Finder integration
resource: agentmemory://observation/obs_mxoq3uh1_6f264db001c5
tags: ["macOS Finder integration", "loopback helper", "custom protocol fallback", "bridge pattern", "client-server communication", "fileread"]
timestamp: 2026-12-15T13:14:24.901484+00:00
source: agentmemory
session_id: local-f1828606f64443f46a17f93ee1f31900ace15d37cb15fbe12b84fa4849e5d3ca
importance: 5
confidence: 1
---
# Summary

The agent used SSH to inspect the contents of `reveal-in-finder.js`. This file implements the client-side logic for a "Reveal in Finder" feature, which works by POSTing item data to a local loopback server on the user's Mac to bypass browser security restrictions.

## Facts
- The file `/alpha/sites/cc/admin/reveal-in-finder.js` serves as a UI-agnostic bridge to trigger macOS `open -R` via a local helper.
- It communicates with a loopback helper running on `http://127.0.0.1:8765`.
- The helper re-validates item records against the Mac designs root (`/Volumes/design/Laser/Panels/Categories`) to prevent arbitrary path revelation.
- The JS function `reveal(item, opts)` returns a Promise with statuses: ok, missing, invalid, no_path, unsupported_platform, error, or helper_unavailable.
- The item record structure includes: `{id, category, subdir, file, relPath, path, ...}`.

## Concepts
- macOS Finder integration
- loopback helper
- custom protocol fallback
- bridge pattern
- client-server communication

## Files
- `/alpha/sites/cc/admin/reveal-in-finder.js`

_Importance: 5 · Confidence: 1_
