---
type: discovery
title: Skill Discovery: email-inbox-triage
description: Viewing details for the email triage skill
resource: agentmemory://observation/obs_mtr1intc_41bef998e2b8
tags: ["email triage", "thread-aware prioritization", "inbox zero", "batch approval workflow", "discovery"]
timestamp: 2026-09-07T09:30:34.892989+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_043025
importance: 5
confidence: 1
---
# Summary

The user retrieved the documentation for the `email-inbox-triage` skill. This skill provides a structured procedure for managing an inbox by classifying threads and drafting context-aware replies via connector skills.

## Facts
- Skill name: email-inbox-triage
- Purpose: Prioritize email threads and draft replies safely.
- Dependencies: Requires connector skills `himalaya` or `google-workspace`.
- Core workflow: Set scope -> Retrieve threads -> Classify (urgent, reply, action, waiting, reference, noise) -> Draft replies -> User approval -> Apply/Verify.
- Safety policy: Defaults to read and draft; does not send or delete without explicit permission.

## Concepts
- email triage
- thread-aware prioritization
- inbox zero
- batch approval workflow

## Files
- `email-inbox-triage`

_Importance: 5 · Confidence: 1_
