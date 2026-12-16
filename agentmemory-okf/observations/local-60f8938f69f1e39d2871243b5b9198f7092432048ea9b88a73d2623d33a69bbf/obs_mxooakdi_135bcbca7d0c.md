---
type: CommandRun
title: Verify health and test /reveal endpoint
description: Testing API response and Finder integration via curl and osascript
resource: agentmemory://observation/obs_mxooakdi_135bcbca7d0c
tags: ["REST API testing", "macOS Finder integration", "path resolution", "osascript", "commandrun"]
timestamp: 2026-12-15T12:23:39.174087+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 5
confidence: 1
---
# Summary

The user executed a compound terminal command to validate the system's health and the functionality of the /reveal endpoint. The tests confirmed that the API can correctly map relative paths to absolute volumes and trigger the macOS Finder 'reveal' action.

## Facts
- Health check at http://127.0.0.1:8765/health returned status ok on Darwin.
- POST request to /reveal with X-CC-Reveal header successfully returned HTTP 200.
- The /reveal endpoint correctly resolves the path /Volumes/design/Laser/Panels/Categories/Art_Nouveau/24.dxf.
- Finder selection via osascript confirmed the file was successfully revealed in the file system.

## Concepts
- REST API testing
- macOS Finder integration
- path resolution
- osascript

## Files
- `/Volumes/design/Laser/Panels/Categories/Art_Nouveau/24.dxf`

_Importance: 5 · Confidence: 1_
