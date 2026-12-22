---
type: Search
title: Viewed email-inbox-triage skill definition
description: skill_view returned skill metadata and full procedure content
resource: agentmemory://observation/obs_mxvwy9t3_068b62de70d6
tags: ["email triage workflow", "thread-aware prioritization", "reply drafting with approval batch", "himalaya connector", "google-workspace connector", "SMTP duplicate mail on save-to-Sent failure", "search"]
timestamp: 2026-12-20T14:00:25.382631+00:00
source: agentmemory
session_id: local-ec0135cb89ec74c7472206261371415fc6d7d9a679d40ed6341d870bf46e5b2d
importance: 4
confidence: 1
---
# Summary

Retrieved the email-inbox-triage skill definition via skill_view. The skill defines a bounded inbox triage procedure spanning scope setting, thread retrieval, classification, reply drafting, approval batching, and verified application, relying on himalaya or google-workspace connectors for provider commands. This matters because it establishes the agent's email handling policy, including read-default safety and duplicate-mail risks.

## Facts
- Skill name: email-inbox-triage, version 0.1.0, author Ben Barclay (benbarclay), Hermes Agent, license MIT
- Description: Triage an inbox: prioritize threads, draft replies safely. Tags: Email, Inbox, Triage, Replies, Productivity
- Related skills: himalaya, google-workspace (connector skills own provider commands)
- Platforms: linux, macos, windows
- Default mutation boundary is read + draft only; send/delete require explicit approval
- Thread dispositions: urgent reply, reply, action without reply, waiting, reference, noise
- Output shape: Needs attention now, Replies to approve, Actions without replies, Waiting on others, Reference/noise summary, Coverage and failures
- Key pitfall: blind retry after SMTP succeeded but save-to-Sent failed causes duplicate mail

## Concepts
- email triage workflow
- thread-aware prioritization
- reply drafting with approval batch
- himalaya connector
- google-workspace connector
- SMTP duplicate mail on save-to-Sent failure

## Files
- `skill:email-inbox-triage`

_Importance: 4 · Confidence: 1_
