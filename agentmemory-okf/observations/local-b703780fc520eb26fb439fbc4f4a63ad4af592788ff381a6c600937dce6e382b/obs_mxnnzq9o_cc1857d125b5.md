---
type: discovery
title: Discover personal-assistant skill details
description: Inspecting the personal-assistant plugin capabilities and guidelines
resource: agentmemory://observation/obs_mxnnzq9o_cc1857d125b5
tags: ["persistent control plane", "state-loop claims", "Japanese keigo (です/ます)", "Korean 존댓말 (합니다/해요)", "workflow checkpoints", "discovery"]
timestamp: 2026-12-14T19:27:27.420680+00:00
source: agentmemory
session_id: local-b703780fc520eb26fb439fbc4f4a63ad4af592788ff381a6c600937dce6e382b
importance: 7
confidence: 1
---
# Summary

The agent inspected the `personal-assistant` skill to understand its architecture, language requirements for Japanese and Korean providers, and its state management via checkpoints. This establishes the operational boundaries for managing personal workflows and durable context.

## Facts
- The personal-assistant plugin provides a persistent control plane for context, durable follow-through, and reconciliation.
- Hermes owns provider tools/credentials, while PA manages domain workflows like calendar, inbox, and travel.
- Language rules require polite local language (Japanese keigo です/ます, Korean 존댓말 합니다/해요) for providers.
- Checkpoints are implemented via `pa(operation="action_upsert", ...)` to allow resuming workflows across sessions.
- Setup is triggered by commands like "grill me" using the `pa-setup` skill.

## Concepts
- persistent control plane
- state-loop claims
- Japanese keigo (です/ます)
- Korean 존댓말 (합니다/해요)
- workflow checkpoints

## Files
- `personal-assistant:personal-assistant`

_Importance: 7 · Confidence: 1_
