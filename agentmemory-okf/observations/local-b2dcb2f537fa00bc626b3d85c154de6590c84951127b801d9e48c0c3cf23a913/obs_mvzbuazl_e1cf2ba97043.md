---
type: discovery
title: Skill Discovery: email-inbox-triage
description: Detailed capability specification for email management
resource: agentmemory://observation/obs_mvzbuazl_e1cf2ba97043
tags: ["email triage", "thread-aware prioritization", "disposition classification", "inbox management", "batch approval workflow", "discovery"]
timestamp: 2026-11-02T14:01:08.379391+00:00
source: agentmemory
session_id: local-b2dcb2f537fa00bc626b3d85c154de6590c84951127b801d9e48c0c3cf23a913
importance: 5
confidence: 1
---
# Summary

Discovered the specification for the email-inbox-triage skill. This skill orchestrates inbox management by using connector skills to retrieve threads, classify them into specific dispositions, and propose a batch of actions (drafts, labels, etc.) for user approval.

## Facts
- Skill name: email-inbox-triage (v0.1.0)
- Functionality: Prioritize threads, classify dispositions, and draft replies.
- Relies on connector skills: himalaya and google-workspace.
- Classification dispositions: urgent reply, reply, action without reply, waiting, reference, noise.
- Safety protocol: Default to read/draft; requires explicit approval before sending/deleting.
- Avoids duplicate emails by checking 'Sent' folder if SMTP succeeds but save-to-Sent fails.

## Concepts
- email triage
- thread-aware prioritization
- disposition classification
- inbox management
- batch approval workflow

_Importance: 5 · Confidence: 1_
