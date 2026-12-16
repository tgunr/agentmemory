---
type: discovery
title: Skill Discovery: email-inbox-triage
description: Detailed definition of the email triage workflow
resource: agentmemory://observation/obs_mtqg2iep_7750183f4ee3
tags: ["email triage", "thread-aware prioritization", "approval workflow", "inbox zero", "discovery"]
timestamp: 2026-09-06T23:30:09.455586+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_183002
importance: 5
confidence: 1
---
# Summary

The agent inspected the 'email-inbox-triage' skill to understand its operational procedure. This skill is designed to turn a mailbox into a decision queue by classifying threads and drafting replies for user approval.

## Facts
- The skill manages thread-aware prioritization and reply policy.
- It relies on connector skills `himalaya` and `google-workspace` for provider commands.
- Standard dispositions include: urgent reply, reply, action without reply, waiting, reference, and noise.
- Default safety policy is 'read + draft' rather than 'send/delete'.
- Requires an approval batch process for all mutations (send, label, archive).

## Concepts
- email triage
- thread-aware prioritization
- approval workflow
- inbox zero

## Files
- `email-inbox-triage`

_Importance: 5 · Confidence: 1_
