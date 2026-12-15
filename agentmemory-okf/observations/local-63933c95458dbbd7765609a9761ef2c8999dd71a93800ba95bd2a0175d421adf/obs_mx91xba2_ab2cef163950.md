---
type: discovery
title: Skill Discovery: email-inbox-triage
description: Inspection of the email triage skill definition
resource: agentmemory://observation/obs_mx91xba2_ab2cef163950
tags: ["email triage", "thread-aware prioritization", "disposition classification", "approval batching", "discovery"]
timestamp: 2026-12-04T14:00:56.666602+00:00
source: agentmemory
session_id: local-63933c95458dbbd7765609a9761ef2c8999dd71a93800ba95bd2a0175d421adf
importance: 5
confidence: 1
---
# Summary

The agent retrieved the definition for the 'email-inbox-triage' skill. This skill provides a structured procedure for inbox management, including thread classification, context-aware drafting, and a batch approval process to prevent unauthorized sending or deleting.

## Facts
- Skill name: email-inbox-triage (version 0.1.0)
- Purpose: Prioritize inbox threads and draft replies safely.
- Dependencies: Requires connector skills 'himalaya' or 'google-workspace'.
- Dispositions: urgent reply, reply, action without reply, waiting, reference, noise.
- Safety constraint: Default mode is read + draft; does not imply permission to send/delete without explicit approval.

## Concepts
- email triage
- thread-aware prioritization
- disposition classification
- approval batching

## Files
- `email-inbox-triage`

_Importance: 5 · Confidence: 1_
