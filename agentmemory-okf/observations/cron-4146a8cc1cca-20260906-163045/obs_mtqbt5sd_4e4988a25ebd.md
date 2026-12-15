---
type: discovery
title: Skill Discovery: email-inbox-triage
description: Detailed procedure for inbox management and prioritization
resource: agentmemory://observation/obs_mtqbt5sd_4e4988a25ebd
tags: ["email triage", "thread-aware prioritization", "approval batching", "inbox zero", "discovery"]
timestamp: 2026-09-06T21:30:54.731925+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_163045
importance: 5
confidence: 1
---
# Summary

The system retrieved the definition and operational procedure for the email-inbox-triage skill. This skill manages the end-to-end process of mailbox triage, from classification to drafting replies, emphasizing safety and user approval for mutations.

## Facts
- The skill 'email-inbox-triage' is designed to prioritize threads and draft replies safely.
- It relies on connector skills 'himalaya' and 'google-workspace' for provider commands.
- The workflow includes: scoping, retrieving complete threads, classifying threads, drafting replies, presenting approval batches, and applying/verifying actions.
- Thread dispositions include: urgent reply, reply, action without reply, waiting, reference, and noise.
- Strict policy: defaults to read + draft; does not imply permission to send or delete without explicit approval.

## Concepts
- email triage
- thread-aware prioritization
- approval batching
- inbox zero

## Files
- `email-inbox-triage`

_Importance: 5 · Confidence: 1_
