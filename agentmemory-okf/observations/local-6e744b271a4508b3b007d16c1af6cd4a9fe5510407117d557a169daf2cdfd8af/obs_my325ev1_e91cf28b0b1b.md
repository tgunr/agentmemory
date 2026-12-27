---
type: Observation
title: email-inbox-triage skill metadata retrieved via skill_view
description: Tool call returned skill definition, tags, related skills, and 6-step triage procedure
resource: agentmemory://observation/obs_my325ev1_e91cf28b0b1b
tags: ["email triage workflow", "connector skill pattern", "approval batch for provider mutations", "Eメールトリアージ", "observation"]
timestamp: 2026-12-25T14:00:19.837840+00:00
source: agentmemory
session_id: local-6e744b271a4508b3b007d16c1af6cd4a9fe5510407117d557a169daf2cdfd8af
importance: 4
confidence: 1
---
# Summary

A post_tool_call hook captured the result of viewing the email-inbox-triage skill metadata. The skill defines an email triage workflow with connector skills (himalaya, google-workspace) handling provider commands, while this skill owns prioritization and reply policy. It includes a six-step procedure emphasizing read-plus-draft defaults, explicit approval batches, and verification of sent state to avoid duplicate emails on SMTP errors.

## Facts
- Skill name: email-inbox-triage
- Description: Triage an inbox: prioritize threads, draft replies safely.
- Tags: Email, Inbox, Triage, Replies, Productivity
- Related skills: himalaya, google-workspace
- Author: Ben Barclay (benbarclay), Hermes Agent
- License: MIT, version 0.1.0
- Platforms: linux, macos, windows
- Procedure: set inbox scope, retrieve complete threads, classify threads, draft replies, present approval batch, apply and verify
- Default action boundary is read + draft, not send or delete

## Concepts
- email triage workflow
- connector skill pattern
- approval batch for provider mutations
- Eメールトリアージ

## Files
- `skill:email-inbox-triage`

_Importance: 4 · Confidence: 1_
