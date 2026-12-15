---
type: discovery
title: Session Start Hook Triggered
description: Kilo Server runtime session initialization
resource: agentmemory://observation/obs_mvbeymre_b632e6bd5c90
tags: ["session lifecycle", "plugin runtime", "session.updated", "discovery"]
timestamp: 2026-10-16T20:22:00.888Z
source: agentmemory
session_id: evt_14660f18a001bn7NmH5Kse7GuR
importance: 3
confidence: 0.9
---
# Summary

The Kilo Server runtime initiated a new session, providing the local project path. This confirms the environment is active and establishes the working directory for the plugin.

## Facts
- The session.updated event was triggered via the SessionStart hook.
- The project runtime directory is located at /Users/davec/Library/Application Support/Kilo Desktop/plugins/kilo-server/runtime.

## Concepts
- session lifecycle
- plugin runtime
- session.updated

## Files
- `/Users/davec/Library/Application Support/Kilo Desktop/plugins/kilo-server/runtime`

_Importance: 3 · Confidence: 0.9_
