---
type: discovery
title: Discover email-inbox-triage skill
description: Viewing skill definition for inbox management
resource: agentmemory://observation/obs_mxj20ci8_0fe7030be38a
tags: ["email triage", "thread classification", "skill orchestration", "inbox zero", "discovery"]
timestamp: 2026-12-11T14:00:59.984477+00:00
source: agentmemory
session_id: local-d133cf5420c159cb6c072ad6330a02f54fd44e723c53c6df15d6a3a58c42d56d
importance: 3
confidence: 1
---
# Summary

The agent retrieved the documentation for the 'email-inbox-triage' skill. This skill provides a high-level workflow for managing email inboxes by classifying threads and drafting responses via underlying connector skills.

## Facts
- Skill name: email-inbox-triage
- Purpose: Prioritize threads, classify dispositions, and draft replies.
- Depends on connector skills: himalaya, google-workspace
- Classifications include: urgent reply, reply, action without reply, waiting, reference, noise
- Safety policy: Defaults to read + draft; does not imply permission to send or delete without explicit approval

## Concepts
- email triage
- thread classification
- skill orchestration
- inbox zero

## Files
- `email-inbox-triage`

_Importance: 3 · Confidence: 1_
