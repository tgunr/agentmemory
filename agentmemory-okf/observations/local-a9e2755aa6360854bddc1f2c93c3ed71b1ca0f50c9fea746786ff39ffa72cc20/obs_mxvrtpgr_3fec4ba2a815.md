---
type: CommandRun
title: Viewed personal-assistant:personal-assistant skill definition
description: skill_view tool call returned plugin context and operational rules
resource: agentmemory://observation/obs_mxvrtpgr_3fec4ba2a815
tags: ["personal-assistant plugin", "Hermes control plane", "durable context and reconciliation", "pa action_upsert checkpoints", "pa-setup", "Japanese keigo", "Korean 존댓말", "commandrun"]
timestamp: 2026-12-20T11:36:54.310218+00:00
source: agentmemory
session_id: local-a9e2755aa6360854bddc1f2c93c3ed71b1ca0f50c9fea746786ff39ffa72cc20
importance: 4
confidence: 1
---
# Summary

The agent invoked skill_view on personal-assistant:personal-assistant, retrieving the full plugin documentation. This establishes the Personal Assistant as Hermes' durable control plane for bounded domain workflows, with specific protocols for language, checkpoints, setup, and authorization boundaries that govern subsequent PA skill invocations.

## Facts
- Skill name: personal-assistant:personal-assistant; success: true
- Part of the 'personal-assistant' plugin with 34 sibling skills (e.g., agent-wallet-payments, travel-action-orchestrator, pa-setup, phone-calls)
- Personal Assistant is Hermes' persistent personal-operations layer owning durable context, action identity, receipts, state-loop claims, freshness, and reconciliation state
- Hermes retains provider tools, credentials, scheduling, normal policy, and conversation transport; installation starts no jobs and Daily Ops/conversation delivery are opt-in
- Language rules: reply in user's language; use Japanese keigo (です/ます) or Korean 존댓말 toward providers; passport-name exactness; katakana/Hangul transliteration confirmation; international phone numbers; times with JST/KST (UTC+09:00)
- Checkpoints use pa(operation="action_upsert", ...) with action_type "note" and kind "checkpoint" to resume later; checkpoint is memory, not approval
- Setup triggered by "grill me" via personal-assistant:pa-setup with {"action":"start","section":"profile"}
- Capability rows or credentials never grant provider-action authority

## Concepts
- personal-assistant plugin
- Hermes control plane
- durable context and reconciliation
- pa action_upsert checkpoints
- pa-setup
- Japanese keigo
- Korean 존댓말

## Files
- `personal-assistant:personal-assistant`

_Importance: 4 · Confidence: 1_
