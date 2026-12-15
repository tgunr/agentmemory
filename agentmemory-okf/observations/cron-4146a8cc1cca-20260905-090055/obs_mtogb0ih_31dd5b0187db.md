---
type: discovery
title: Skill Discovery: email-inbox-triage
description: Details of the email inbox triage skill
resource: agentmemory://observation/obs_mtogb0ih_31dd5b0187db
tags: ["email triage", "thread classification", "human-in-the-loop approval", "inbox zero", "discovery"]
timestamp: 2026-09-05T14:01:13.813968+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_090055
importance: 5
confidence: 1
---
# Summary

The user inspected the 'email-inbox-triage' skill to understand its operational procedure and safety boundaries. The skill is designed to manage mailboxes by classifying threads and preparing batches of actions for user approval.

## Facts
- Skill name: email-inbox-triage
- Purpose: Prioritize threads, classify email disposition, and draft replies safely.
- Related skills: himalaya, google-workspace
- Dispositions include: urgent reply, reply, action without reply, waiting, reference, noise
- Safety policy: Default to read/draft; does not imply permission to send or delete without explicit approval.
- Key workflow: Set scope -> Retrieve threads -> Classify -> Draft -> Approval batch -> Apply/Verify

## Concepts
- email triage
- thread classification
- human-in-the-loop approval
- inbox zero

## Files
- `email-inbox-triage`

_Importance: 5 · Confidence: 1_
