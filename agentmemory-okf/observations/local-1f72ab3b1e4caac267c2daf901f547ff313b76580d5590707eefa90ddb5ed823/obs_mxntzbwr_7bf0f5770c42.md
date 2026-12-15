---
type: discovery
title: Discovery of Personal Assistant Plugin Architecture
description: Exploring the 'personal-assistant' skill and its capabilities
resource: agentmemory://observation/obs_mxntzbwr_7bf0f5770c42
tags: ["persistent control plane", "bounded domain workflows", "state-loop claims", "reconciliation state", "Japanese keigo (です/ます)", "Korean 존댓말 (합니다/해요)", "action_upsert checkpoints", "discovery"]
timestamp: 2026-12-14T22:15:06.507542+00:00
source: agentmemory
session_id: local-1f72ab3b1e4caac267c2daf901f547ff313b76580d5590707eefa90ddb5ed823
importance: 7
confidence: 1
---
# Summary

The agent discovered the capabilities and architectural role of the personal-assistant plugin. This plugin acts as a persistent operational layer for managing state, checkpoints, and domain-specific workflows like travel and household administration.

## Facts
- The 'personal-assistant' plugin provides a persistent control plane for durable context, action identity, and reconciliation.
- Hermes retains ownership of provider tools and credentials, while the PA plugin manages bounded domain workflows (e.g., calendar, travel, shopping).
- The plugin supports specific linguistic requirements for Japanese (keigo/です/ます) and Korean (존댓말/합니다/해요).
- Checkpoints are implemented via 'action_upsert' to allow state resumption across chat sessions.
- Sibling skills include travel-related orchestration, daily-ops, and various booking/refund services.

## Concepts
- persistent control plane
- bounded domain workflows
- state-loop claims
- reconciliation state
- Japanese keigo (です/ます)
- Korean 존댓말 (합니다/해요)
- action_upsert checkpoints

## Files
- `personal-assistant:personal-assistant`

_Importance: 7 · Confidence: 1_
