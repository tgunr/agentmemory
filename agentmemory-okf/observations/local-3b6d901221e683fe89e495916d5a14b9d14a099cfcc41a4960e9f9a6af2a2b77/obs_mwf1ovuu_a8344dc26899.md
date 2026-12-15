---
type: discovery
title: Skill Discovery: email-inbox-triage
description: Detailed procedure for email prioritization and reply drafting
resource: agentmemory://observation/obs_mwf1ovuu_a8344dc26899
tags: ["email triage", "thread-aware prioritization", "approval batching", "SMTP duplicate prevention", "discovery"]
timestamp: 2026-11-13T14:01:18.117328+00:00
source: agentmemory
session_id: local-3b6d901221e683fe89e495916d5a14b9d14a099cfcc41a4960e9f9a6af2a2b77
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the 'email-inbox-triage' skill. This skill provides a structured framework for managing email workloads by classifying threads and drafting replies subject to user approval, utilizing specific connector skills for provider interaction.

## Facts
- Skill name: email-inbox-triage (v0.1.0)
- Relies on connector skills: himalaya and google-workspace
- Core workflow: Set scope -> Retrieve threads -> Classify (urgent, reply, action, waiting, reference, noise) -> Draft -> Approval batch -> Apply/Verify
- Safety constraint: Default to read + draft; do not send/delete without explicit permission
- Prevents duplicate emails by checking Sent folder if SMTP success/save-to-sent-fail ambiguity occurs

## Concepts
- email triage
- thread-aware prioritization
- approval batching
- SMTP duplicate prevention

## Files
- `email-inbox-triage`

_Importance: 5 · Confidence: 1_
