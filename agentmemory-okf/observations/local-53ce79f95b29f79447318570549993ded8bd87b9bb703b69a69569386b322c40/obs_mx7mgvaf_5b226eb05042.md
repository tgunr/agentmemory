---
type: discovery
title: Skill Discovery: email-inbox-triage
description: Detailed specification for the email inbox triage skill
resource: agentmemory://observation/obs_mx7mgvaf_5b226eb05042
tags: ["email triage", "thread-aware prioritization", "skill-based architecture", "inbox zero", "discovery"]
timestamp: 2026-12-03T14:00:29.031607+00:00
source: agentmemory
session_id: local-53ce79f95b29f79447318570549993ded8bd87b9bb703b69a69569386b322c40
importance: 3
confidence: 1
---
# Summary

The agent discovered the 'email-inbox-triage' skill via skill_view. This skill provides a structured procedure for managing inboxes, including classification, thread-aware prioritization, and safe draft generation.

## Facts
- Skill name: email-inbox-triage (version 0.1.0)
- Depends on connector skills: himalaya and google-workspace
- Primary goal: Prioritize threads, classify importance, and draft replies
- Classifications include: urgent reply, reply, action without reply, waiting, reference, and noise
- Safety protocol: Defaults to read + draft; does not assume permission to send or delete

## Concepts
- email triage
- thread-aware prioritization
- skill-based architecture
- inbox zero

_Importance: 3 · Confidence: 1_
