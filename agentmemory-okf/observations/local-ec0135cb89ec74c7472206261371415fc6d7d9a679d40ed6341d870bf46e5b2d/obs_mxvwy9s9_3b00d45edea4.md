---
type: discovery
title: Viewed personal-assistant skill documentation
description: skill_view for plugin:personal-assistant:personal-assistant returned plugin context and sibling skills
resource: agentmemory://observation/obs_mxvwy9s9_3b00d45edea4
tags: ["Personal Assistant plugin", "Hermes control plane", "pa() operation", "checkpoint pattern", "Japanese keigo / Korean 존댓말", "discovery"]
timestamp: 2026-12-20T14:00:25.351457+00:00
source: agentmemory
session_id: local-ec0135cb89ec74c7472206261371415fc6d7d9a679d40ed6341d870bf46e5b2d
importance: 3
confidence: 1
---
# Summary

The skill_view tool retrieved the full documentation for the personal-assistant skill, revealing it as a persistent personal-operations layer within Hermes. The output describes the plugin's control-plane responsibilities, language and localization requirements, checkpoint mechanism for durable follow-through, and setup flow. This matters because it defines how the PA plugin coordinates bounded domain workflows (calendar, inbox, travel, shopping) while Hermes maintains provider authority.

## Facts
- Skill name: personal-assistant:personal-assistant, part of the personal-assistant plugin
- Plugin owns durable context, action identity, receipts, state-loop claims, freshness, and reconciliation state
- Hermes retains provider tools, credentials, scheduling, normal policy, and conversation transport
- Sibling skills include agent-wallet-payments, airline-check-in, answering-calls, daily-ops, pa-setup, phone-calls, travel-action-orchestrator, travel-ledger, trip-concierge, and many others
- Language rules: reply in user's language; use Japanese keigo (です/ます) or Korean 존댓말 toward providers; use international phone numbers; state times with JST/KST (UTC+09:00)
- Checkpoints saved via pa(operation="action_upsert", data={action_type: "note", ...}) for resumable workflows
- Setup triggered by "grill me" or interview requests loads personal-assistant:pa-setup with {"action":"start","section":"profile"}

## Concepts
- Personal Assistant plugin
- Hermes control plane
- pa() operation
- checkpoint pattern
- Japanese keigo / Korean 존댓말

## Files
- `personal-assistant:personal-assistant`

_Importance: 3 · Confidence: 1_
