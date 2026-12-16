---
type: discovery
title: Skill Discovery: email-inbox-triage
description: Detailed capability definition for email management
resource: agentmemory://observation/obs_mwrwm5lf_8bb2d182a21d
tags: ["email triage", "thread-aware prioritization", "batch approval workflow", "inbox zero", "discovery"]
timestamp: 2026-11-22T14:00:13.006264+00:00
source: agentmemory
session_id: local-8b66bf3ef9e78198fdb9c6455b83ca7f764d20473085d2cd22c03091e7c1c7b9
importance: 5
confidence: 1
---
# Summary

The agent retrieved the definition for the 'email-inbox-triage' skill. This skill provides a structured procedure for managing email inboxes by classifying threads and drafting replies for user approval.

## Facts
- Skill name: email-inbox-triage
- Dependencies: requires connector skills 'himalaya' or 'google-workspace'
- Core workflow: scope setting, thread retrieval, classification, drafting, approval batching, and verification
- Classification dispositions: urgent reply, reply, action without reply, waiting, reference, noise
- Safety constraint: default to read + draft; does not imply permission to send or delete without explicit approval

## Concepts
- email triage
- thread-aware prioritization
- batch approval workflow
- inbox zero

## Files
- `email-inbox-triage`

_Importance: 5 · Confidence: 1_
