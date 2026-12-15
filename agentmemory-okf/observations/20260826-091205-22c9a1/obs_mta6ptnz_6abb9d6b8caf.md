---
type: decision
title: Clarify /tq14 implementation requirements
description: Defining scope and model switching mechanism for /tq14 command
resource: agentmemory://observation/obs_mta6ptnz_6abb9d6b8caf
tags: ["live model switching", "profile management", "ai.hermes.gateway", "decision"]
timestamp: 2026-08-26T14:24:02.156113+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 6
confidence: 0.9
---
# Summary

The user specified the scope and behavior for the /tq14 command. It will operate on the current 'default' profile and implement a live switch mechanism to avoid the need for a manual /reset command.

## Facts
- The /tq14 command will target the 'default' profile (ai.hermes.gateway).
- The command will attempt a live model switch instead of just editing config.yaml and requiring a /reset.

## Concepts
- live model switching
- profile management
- ai.hermes.gateway

_Importance: 6 · Confidence: 0.9_
