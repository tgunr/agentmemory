---
type: FileRead
title: Viewed personal-assistant plugin skill
description: Loaded main skill description for the personal-assistant plugin
resource: agentmemory://observation/obs_mxytztpt_20ccfe5791e9
tags: ["personal assistant control plane", "Hermes plugin architecture", "checkpoint and resumption", "exact-action authorization", "fileread"]
timestamp: 2026-12-22T15:00:57.521868+00:00
source: agentmemory
session_id: local-986b33ced2fd1aa7dfac5ba6311a731e779054f790730a6b3263ec6e6c7b10f9
importance: 3
confidence: 1
---
# Summary

The personal-assistant skill was loaded to provide context for the control plane. It defines the plugin's architecture, language conventions, checkpoint mechanism, and opt-in operational model. This is the foundational skill that other PA sibling skills build upon.

## Facts
- Skill name: personal-assistant:personal-assistant; loaded successfully with no errors
- Persistent personal-operations layer for Hermes; owns durable context, action identity, receipts, state-loop claims, freshness, and reconciliation state
- Hermes owns provider tools, credentials, scheduling, normal policy, and conversation transport
- Bounded domains: calendar, inbox, meetings, household administration, shopping, travel
- Installation starts no jobs; Daily Ops and conversation delivery are opt-in
- Language rules: reply in user's language; polite local language for providers (Japanese keigo, Korean 존댓말); Latin-letter name as on passport; international phone format; JST/KST time zones
- Checkpoints saved via pa(operation="action_upsert", data={action_type: "note", ...}) for resumption across chats
- Setup triggered by user saying "grill me" or asking to be interviewed about work/preferences/routines

## Concepts
- personal assistant control plane
- Hermes plugin architecture
- checkpoint and resumption
- exact-action authorization

## Files
- `personal-assistant:personal-assistant`

_Importance: 3 · Confidence: 1_
