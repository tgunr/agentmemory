---
type: discovery
title: Personal Assistant plugin skill documentation retrieved
description: skill_view returned full bundle context and operational guide for personal-assistant:personal-assistant
resource: agentmemory://observation/obs_my325et7_cc8bf659b4d8
tags: ["Personal Assistant plugin", "Hermes control plane", "checkpoint system", "pa-setup", "durable context", "discovery"]
timestamp: 2026-12-25T14:00:19.771540+00:00
source: agentmemory
session_id: local-6e744b271a4508b3b007d16c1af6cd4a9fe5510407117d557a169daf2cdfd8af
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the complete documentation for the personal-assistant:personal-assistant skill, revealing it as a durable control plane layer within Hermes. The output details sibling skills, language and localization requirements, checkpoint persistence mechanics, and setup triggers, which is essential context for understanding how personal operations workflows are bounded and authorized in this system.

## Facts
- Skill name: personal-assistant:personal-assistant, part of the personal-assistant plugin
- Sibling skills include agent-wallet-payments, airline-check-in, answering-calls, daily-ops, pa-setup, phone-calls, travel-action-orchestrator, trip-concierge, and many others
- Personal Assistant is a persistent personal-operations layer for Hermes owning durable context, action identity, receipts, state-loop claims, freshness, and reconciliation state
- Hermes retains ownership of provider tools, credentials, scheduling, normal policy, and conversation transport
- Language rules: reply in user's language; use polite local provider language (Japanese keigo です/ます, Korean 존댓말 합니다/해요); use international phone numbers; state times with JST/KST (UTC+09:00)
- Checkpoints use pa(operation="action_upsert", data={action_type:"note", source_id, action_kind:"checkpoint", occurrence, fields}) to save review/login/verification/handoff state for later resumption
- Setup is triggered by "grill me" via personal-assistant:pa-setup; installation starts no jobs; Daily Ops and conversation delivery are opt-in

## Concepts
- Personal Assistant plugin
- Hermes control plane
- checkpoint system
- pa-setup
- durable context

## Files
- `personal-assistant:personal-assistant`

_Importance: 5 · Confidence: 1_
