---
type: discovery
title: Skill Discovery: email-inbox-triage
description: Detailed capability definition for inbox management
resource: agentmemory://observation/obs_mtof87tb_c6926449e56a
tags: ["inbox triage", "thread-aware prioritization", "mutation boundary", "approval batching", "SMTP idempotency", "discovery"]
timestamp: 2026-09-05T13:31:03.693035+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_083050
importance: 5
confidence: 1
---
# Summary

The user inspected the 'email-inbox-triage' skill to understand its operational logic and constraints. This skill is designed to turn an inbox into a decision queue while maintaining strict safety boundaries regarding message mutations.

## Facts
- The skill 'email-inbox-triage' manages thread-aware prioritization and reply drafting.
- It relies on connector skills 'himalaya' and 'google-workspace' for provider-level commands.
- The procedure involves scope setting, thread retrieval, classification (urgent, reply, action, waiting, reference, noise), drafting, and approval batches.
- Safety constraints: Defaults to 'read + draft' rather than 'send/delete'; prevents duplicate emails by verifying Sent state after SMTP failures.

## Concepts
- inbox triage
- thread-aware prioritization
- mutation boundary
- approval batching
- SMTP idempotency

## Files
- `email-inbox-triage`

_Importance: 5 · Confidence: 1_
