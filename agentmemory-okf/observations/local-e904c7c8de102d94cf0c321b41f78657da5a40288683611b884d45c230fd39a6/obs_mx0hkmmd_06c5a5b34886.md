---
type: discovery
title: Skill Discovery: email-inbox-triage
description: Retrieved definition for the email triage skill
resource: agentmemory://observation/obs_mx0hkmmd_06c5a5b34886
tags: ["email triage", "thread-aware prioritization", "approval batch pattern", "connector skill architecture", "discovery"]
timestamp: 2026-11-28T14:09:03.109401+00:00
source: agentmemory
session_id: local-e904c7c8de102d94cf0c321b41f78657da5a40288683611b884d45c230fd39a6
importance: 5
confidence: 1
---
# Summary

The system discovered the 'email-inbox-triage' skill documentation. This skill manages high-level inbox decision-making and thread prioritization, delegating low-level provider commands to connector skills.

## Facts
- Skill name: email-inbox-triage
- Purpose: Prioritize email threads and draft safe replies.
- Dependencies: relies on 'himalaya' or 'google-workspace' connector skills.
- Workflow: Scope setting -> Thread retrieval -> Classification (6 dispositions) -> Drafting -> Approval batch -> Application/Verification.
- Safety Policy: Defaults to read + draft; does not assume permission to send or delete.

## Concepts
- email triage
- thread-aware prioritization
- approval batch pattern
- connector skill architecture

_Importance: 5 · Confidence: 1_
