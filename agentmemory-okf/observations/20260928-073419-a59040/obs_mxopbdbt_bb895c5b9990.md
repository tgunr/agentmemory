---
type: discovery
title: Skill Discovery: email-inbox-triage
description: Inspection of the email inbox triage skill definition
resource: agentmemory://observation/obs_mxopbdbt_bb895c5b9990
tags: ["email triage", "thread-aware prioritization", "skill orchestration", "mutation boundary", "discovery"]
timestamp: 2026-12-15T12:52:16.313130+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

The agent retrieved the detailed specification for the 'email-inbox-triage' skill. This skill provides a structured workflow for managing email inboxes, including classification, drafting, and batch approval processes.

## Facts
- The skill 'email-inbox-triage' is designed for thread-aware prioritization and safe reply drafting.
- It relies on connector skills 'himalaya' and 'google-workspace' for provider-specific commands.
- Dispositions for classification include: urgent reply, reply, action without reply, waiting, reference, and noise.
- The procedure emphasizes a 'read + draft' default safety policy, avoiding automatic send/delete actions.

## Concepts
- email triage
- thread-aware prioritization
- skill orchestration
- mutation boundary

## Files
- `email-inbox-triage`

_Importance: 4 · Confidence: 1_
