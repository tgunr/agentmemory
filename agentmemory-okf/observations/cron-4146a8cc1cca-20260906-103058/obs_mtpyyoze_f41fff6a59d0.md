---
type: discovery
title: Skill Discovery: email-inbox-triage
description: Detailed specification for the email triage skill
resource: agentmemory://observation/obs_mtpyyoze_f41fff6a59d0
tags: ["email triage", "thread-aware prioritization", "approval batching", "connector skills", "inbox zero", "discovery"]
timestamp: 2026-09-06T15:31:17.872315+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_103058
importance: 5
confidence: 1
---
# Summary

The agent inspected the 'email-inbox-triage' skill to understand its operational procedures, classification logic, and safety boundaries. This skill acts as a high-level orchestrator for email management by leveraging underlying connector skills.

## Facts
- Skill name: email-inbox-triage
- Purpose: Prioritize email threads and draft replies safely.
- Dependencies: Uses 'himalaya' or 'google-workspace' connector skills for provider commands.
- Core Workflow: Set scope -> Retrieve threads -> Classify (urgent, reply, action, waiting, reference, noise) -> Draft replies -> Approval batch -> Apply/Verify.
- Safety constraint: Default to read + draft; does not imply permission to send or delete without explicit user approval.
- Key pitfall: Avoid duplicate emails caused by retrying when SMTP succeeds but save-to-Sent fails.

## Concepts
- email triage
- thread-aware prioritization
- approval batching
- connector skills
- inbox zero

## Files
- `email-inbox-triage`

_Importance: 5 · Confidence: 1_
