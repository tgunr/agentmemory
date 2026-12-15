---
type: discovery
title: Skill Discovery: email-inbox-triage
description: Detailed documentation for the email triage skill
resource: agentmemory://observation/obs_mw0r9vvl_97dbe229fe85
tags: ["email triage", "thread-aware prioritization", "inbox zero", "mutation boundary", "SMTP retry safety", "discovery"]
timestamp: 2026-11-03T14:00:55.711848+00:00
source: agentmemory
session_id: local-21b968108337cec46d34d701d6cf72e3ce37e1afaa48844ea4ef446892bd0fb5
importance: 5
confidence: 1
---
# Summary

Discovered the operational documentation for the email-inbox-triage skill. This skill provides a structured workflow for managing mailboxes, from thread classification to batch approval of replies and actions.

## Facts
- Skill name: email-inbox-triage (v0.1.0)
- Depends on connector skills: himalaya, google-workspace
- Primary function: Prioritize threads and draft replies without direct send/delete permissions by default
- Uses specific thread dispositions: urgent reply, reply, action without reply, waiting, reference, noise
- Includes safety protocols for SMTP retries to prevent duplicate emails

## Concepts
- email triage
- thread-aware prioritization
- inbox zero
- mutation boundary
- SMTP retry safety

_Importance: 5 · Confidence: 1_
