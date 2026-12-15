---
type: discovery
title: SessionStart Hook Triggered
description: Initial session update observation
resource: agentmemory://observation/obs_mvcs71bx_6c366cd256ab
tags: ["session lifecycle", "plugin runtime environment", "SessionStart", "discovery"]
timestamp: 2026-10-17T19:20:14.203Z
source: agentmemory
session_id: evt_14b4ebe4d001QtKdfM9VWUo2sU
importance: 2
confidence: 1
---
# Summary

The SessionStart hook triggered an update event, revealing the filesystem location for the Kilo Desktop plugin runtime. This establishes the working directory for the server plugin environment.

## Facts
- Hook name: SessionStart
- Event type: session.updated
- Project runtime path: /Users/davec/Library/Application Support/Kilo Desktop/plugins/kilo-server/runtime

## Concepts
- session lifecycle
- plugin runtime environment
- SessionStart

## Files
- `/Users/davec/Library/Application Support/Kilo Desktop/plugins/kilo-server/runtime`

_Importance: 2 · Confidence: 1_
