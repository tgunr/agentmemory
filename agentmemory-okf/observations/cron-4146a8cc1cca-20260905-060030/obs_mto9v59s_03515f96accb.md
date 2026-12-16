---
type: discovery
title: Skill Discovery: email-inbox-triage
description: Detailed capability overview for email management
resource: agentmemory://observation/obs_mto9v59s_03515f96accb
tags: ["Email Triage", "Thread-aware prioritization", "Inbox Zero", "Mutation boundary", "SMTP error handling", "discovery"]
timestamp: 2026-09-05T11:00:55.790215+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_060030
importance: 5
confidence: 1
---
# Summary

The user queried the 'email-inbox-triage' skill to understand its operational logic. The skill manages thread-aware prioritization and reply drafting by leveraging connector skills, following a strict 6-step procedure from scope setting to verification.

## Facts
- Skill name: email-inbox-triage (v0.1.0)
- Primary purpose: Prioritize threads and draft safe replies.
- Dependent connector skills: himalaya, google-workspace
- Core dispositions: urgent reply, reply, action without reply, waiting, reference, noise
- Safety policy: Defaults to read + draft; requires explicit user approval for sending/deleting.
- Key pitfall: Avoid duplicate emails caused by SMTP success/save-to-Sent failure mismatch.

## Concepts
- Email Triage
- Thread-aware prioritization
- Inbox Zero
- Mutation boundary
- SMTP error handling

_Importance: 5 · Confidence: 1_
