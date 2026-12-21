---
type: Observation
title: Skill view: email-inbox-triage
description: Retrieved email inbox triage skill definition via skill_view
resource: agentmemory://observation/obs_mxg74rwi_b295e150ed05
tags: ["skill_view", "email triage", "inbox management", "connector skills", "himalaya", "google-workspace", "observation"]
timestamp: 2026-12-09T14:01:06.114576+00:00
source: agentmemory
session_id: local-35e4da960e0a3d8c9e3d9289a4badb86946493f309283e84600df9a0c7854cb8
importance: 4
confidence: 1
---
# Summary

The agent invoked skill_view to retrieve the email-inbox-triage skill definition. The skill provides a structured, thread-aware inbox triage workflow with explicit disposition categories, draft-only defaults, and user approval before any provider mutations, delegating actual mail operations to connector skills such as himalaya and google-workspace.

## Facts
- Tool skill_view returned skill email-inbox-triage with success status
- Skill description: "Triage an inbox: prioritize threads, draft replies safely."
- Tags: Email, Inbox, Triage, Replies, Productivity
- Related skills: himalaya, google-workspace
- Author: Ben Barclay (benbarclay), Hermes Agent; version 0.1.0; license MIT; platforms linux, macos, windows
- Skill defines six-step procedure: set inbox scope, retrieve complete threads, classify dispositions, draft replies, present approval batch, apply and verify
- Default mutation boundary is read + draft only; send/delete require explicit user approval
- Connector skills (himalaya, google-workspace) own provider commands; triage skill owns prioritization and reply policy
- Duration 2010ms, status ok, no error

## Concepts
- skill_view
- email triage
- inbox management
- connector skills
- himalaya
- google-workspace

_Importance: 4 · Confidence: 1_
