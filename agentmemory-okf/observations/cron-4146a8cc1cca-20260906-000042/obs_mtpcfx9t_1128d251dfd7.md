---
type: discovery
title: Skill Discovery: email-inbox-triage
description: Viewing details for the email triage skill
resource: agentmemory://observation/obs_mtpcfx9t_1128d251dfd7
tags: ["email triage", "thread-aware prioritization", "connector pattern", "inbox zero", "discovery"]
timestamp: 2026-09-06T05:00:50.608058+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_000042
importance: 5
confidence: 1
---
# Summary

The user inspected the 'email-inbox-triage' skill definition. This skill provides a structured workflow for managing an inbox, including classification of threads and drafting context-aware replies using specific connector skills.

## Facts
- Skill name: email-inbox-triage
- Purpose: Prioritize email threads and draft safe replies.
- Depends on connector skills: himalaya and google-workspace.
- Operating principle: High-level decision making (triage) decoupled from provider commands.
- Key dispositions: urgent reply, reply, action without reply, waiting, reference, noise.
- Safety constraint: Default to 'read + draft' only; does not imply permission to 'send' or 'delete' without explicit scope.

## Concepts
- email triage
- thread-aware prioritization
- connector pattern
- inbox zero

## Files
- `email-inbox-triage`

_Importance: 5 · Confidence: 1_
