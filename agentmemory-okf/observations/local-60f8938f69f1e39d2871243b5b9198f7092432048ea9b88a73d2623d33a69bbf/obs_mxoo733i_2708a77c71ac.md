---
type: FileRead
title: Read CcRevealInFinder JS Bridge
description: Analysis of the reveal-in-Finder bridge implementation
resource: agentmemory://observation/obs_mxoo733i_2708a77c71ac
tags: ["macOS Finder integration", "local loopback helper", "custom protocol handler", "path validation security", "fileread"]
timestamp: 2026-12-15T12:20:56.814234+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 5
confidence: 1
---
# Summary

The user read the implementation of the CcRevealInFinder bridge. This bridge allows the web application to request the local macOS Finder to reveal specific files by communicating with a loopback-only local helper service.

## Facts
- The script acts as a UI-agnostic bridge to allow web-based admin actions to trigger Finder on macOS.
- It communicates with a local helper running on http://127.0.0.1:8765 via POST requests.
- Security mechanism: The helper re-validates the item against the Mac designs root (/Volumes/design/Laser/Panels/Categories) to prevent arbitrary path revelation.
- Supports a custom protocol fallback: carltoncrafted-reveal://
- Item record schema: {id, category, subdir, file, relPath, path, ...}

## Concepts
- macOS Finder integration
- local loopback helper
- custom protocol handler
- path validation security

## Files
- `CcRevealInFinder.js`

_Importance: 5 · Confidence: 1_
