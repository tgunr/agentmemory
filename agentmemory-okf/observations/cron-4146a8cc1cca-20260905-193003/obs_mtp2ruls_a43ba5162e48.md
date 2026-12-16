---
type: discovery
title: Skill Discovery: email-inbox-triage
description: Details of the email inbox triage capability
resource: agentmemory://observation/obs_mtp2ruls_a43ba5162e48
tags: ["email triage", "thread-aware prioritization", "batch approval workflow", "connector skills", "discovery"]
timestamp: 2026-09-06T00:30:10.862951+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_193003
importance: 5
confidence: 1
---
# Summary

The user inspected the `email-inbox-triage` skill to understand its operational procedure and constraints. This skill is designed to manage inbox workflow by classifying threads and preparing draft replies for user approval rather than taking autonomous destructive actions.

## Facts
- The skill manages thread-aware prioritization and reply drafting.
- Relies on connector skills: `himalaya` and `google-workspace` for provider commands.
- Follows a 6-step procedure: scope setting, thread retrieval, classification, drafting, approval batching, and application/verification.
- Uses specific dispositions: urgent reply, reply, action without reply, waiting, reference, and noise.
- Includes a safety policy: default to read + draft; requires explicit user approval for sending or deleting.

## Concepts
- email triage
- thread-aware prioritization
- batch approval workflow
- connector skills

_Importance: 5 · Confidence: 1_
