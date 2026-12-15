---
type: discovery
title: Skill Definition: personal-assistant
description: Details of the personal-assistant plugin and its control plane
resource: agentmemory://observation/obs_mxojbeww_a99010768b0f
tags: ["persistent control plane", "state-loop claims", "reconciliation state", "Japanese keigo (です/ます)", "Korean 존댓말 (합니다/해요)", "action checkpointing", "discovery"]
timestamp: 2026-12-15T10:04:20.672593+00:00
source: agentmemory
session_id: local-184d5dddc0b4e340f3bafa84b3a5301eb01e55587dfaebfcb62d4038494ca417
importance: 7
confidence: 1
---
# Summary

The agent discovered the specification for the 'personal-assistant' skill. This skill acts as a persistent control plane for managing complex, multi-step workflows and maintaining state across conversations.

## Facts
- The personal-assistant plugin provides a persistent personal-operations layer for Hermes.
- It manages durable context, action identity, receipts, state-loop claims, freshness, and reconciliation state.
- The plugin handles bounded domain workflows including calendar, inbox, meetings, household administration, shopping, and travel.
- Language rules require polite local language (Japanese keigo です/ます/お願いいたします or Korean 존댓말 합니다/해요) for providers.
- Checkpoints can be saved using `pa(operation="action_upsert", ...)` to allow resuming operations across chat sessions.
- Sibling skills include agent-wallet-payments, airline-check-in, travel-action-orchestrator, and many others.

## Concepts
- persistent control plane
- state-loop claims
- reconciliation state
- Japanese keigo (です/ます)
- Korean 존댓말 (합니다/해요)
- action checkpointing

## Files
- `personal-assistant`

_Importance: 7 · Confidence: 1_
