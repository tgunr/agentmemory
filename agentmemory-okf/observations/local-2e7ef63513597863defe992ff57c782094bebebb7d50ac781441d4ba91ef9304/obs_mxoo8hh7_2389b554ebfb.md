---
type: FileRead
title: Read reveal-in-finder.js
description: Reviewing the bridge implementation for Finder integration
resource: agentmemory://observation/obs_mxoo8hh7_2389b554ebfb
tags: ["macOS Finder integration", "Custom URI schemes", "Loopback helper", "Bridge pattern", "fileread"]
timestamp: 2026-12-15T12:22:02.107310+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 4
confidence: 1
---
# Summary

The agent read the implementation of the reveal-in-finder bridge. This file handles the communication between the web UI and a local macOS helper process to allow users to open files in Finder.

## Facts
- The file implements a JavaScript bridge `CcRevealInFinder.reveal(item)` to trigger macOS Finder via a local helper.
- It communicates via POST to `http://127.0.0.1:8765/reveal` by default.
- Provides a `protocolFallback` mechanism using the `carltoncrafted-reveal://` custom URI scheme.
- The helper validates items against the `/Volumes/design/Laser/Panels/Categories` mount to prevent arbitrary path revelation.
- Item shape expected: `{id: string, category, subdir, file, relPath, path, ...}`.

## Concepts
- macOS Finder integration
- Custom URI schemes
- Loopback helper
- Bridge pattern

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_a8e6443f/reveal-in-finder.js`

_Importance: 4 · Confidence: 1_
