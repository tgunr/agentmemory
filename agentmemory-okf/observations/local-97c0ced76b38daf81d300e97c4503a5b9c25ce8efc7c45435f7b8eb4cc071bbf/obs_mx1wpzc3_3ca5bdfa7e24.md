---
type: discovery
title: Skill Discovery: email-inbox-triage
description: Retrieved detailed definition for the inbox triage capability
resource: agentmemory://observation/obs_mx1wpzc3_3ca5bdfa7e24
tags: ["email triage", "thread-aware prioritization", "connector skill pattern", "human-in-the-loop approval", "discovery"]
timestamp: 2026-11-29T14:00:53.283347+00:00
source: agentmemory
session_id: local-97c0ced76b38daf81d300e97c4503a5b9c25ce8efc7c45435f7b8eb4cc071bbf
importance: 5
confidence: 1
---
# Summary

The system retrieved the documentation for the 'email-inbox-triage' skill. This skill provides a high-level orchestration layer for managing email workflows, including classification and drafting, while delegating actual email provider interactions to connector skills.

## Facts
- Skill name: email-inbox-triage
- Purpose: Prioritizes email threads and drafts replies safely.
- Dependencies: Relies on connector skills `himalaya` and `google-workspace` for provider commands.
- Workflow includes: Setting scope, retrieving complete threads, classifying threads (urgent, reply, action, waiting, reference, noise), drafting replies, and user approval batching.
- Safety policy: Defaults to read + draft; does not imply permission to send or delete without explicit approval.

## Concepts
- email triage
- thread-aware prioritization
- connector skill pattern
- human-in-the-loop approval

## Files
- `email-inbox-triage`

_Importance: 5 · Confidence: 1_
