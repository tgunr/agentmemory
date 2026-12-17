---
type: Error
title: Vision capture failed due to permission error
description: Attempting to capture screen via computer_use tool
resource: agentmemory://observation/obs_mt7ki51j_14fbc0bdc181
tags: ["permission denied", "driver authorization", "screen capture error", "error"]
timestamp: 2026-08-24T18:26:39.749399+00:00
source: agentmemory
session_id: 20260824_131405_6c61c0
importance: 5
confidence: 1
---
# Summary

The attempt to capture the screen for visual feedback failed because the driver's security policy prevents it from interacting with its own authorization process. This prevents the agent from seeing the current desktop state.

## Facts
- Action: capture in vision mode
- Error: Permission denied
- Root cause: cua-driver refuses operations targeting its own authorization process

## Concepts
- permission denied
- driver authorization
- screen capture error

_Importance: 5 · Confidence: 1_
