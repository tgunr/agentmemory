---
type: discovery
title: Discover Email Inbox Triage Skill
description: Skill definition and procedure for email management
resource: agentmemory://observation/obs_mxkhg83h_e845e12ce883
tags: ["email triage", "thread classification", "connector skills", "batch approval workflow", "discovery"]
timestamp: 2026-12-12T14:01:01.181854+00:00
source: agentmemory
session_id: local-ec10e594fafcb1eaa922ad57d9eb3c35ca34b01c639f87328d49f88cfb4201fa
importance: 5
confidence: 1
---
# Summary

The agent retrieved the definition for the 'email-inbox-triage' skill. This skill provides a structured methodology for managing email inboxes through classification and drafted responses using connector skills like himalaya or google-workspace.

## Facts
- Skill name: email-inbox-triage
- Purpose: Prioritize threads and draft replies safely.
- Related connector skills: himalaya, google-workspace
- Core workflow: Set scope -> Retrieve threads -> Classify threads -> Draft replies -> Present approval batch -> Apply/Verify
- Thread dispositions include: urgent reply, reply, action without reply, waiting, reference, and noise
- Safety policy: Default to read + draft; do not send or delete without explicit approval

## Concepts
- email triage
- thread classification
- connector skills
- batch approval workflow

_Importance: 5 · Confidence: 1_
