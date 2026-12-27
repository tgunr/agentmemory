---
type: Observation
title: skill_view returned email-inbox-triage skill definition
description: post_tool_call hook for skill_view with input name email-inbox-triage
resource: agentmemory://observation/obs_mxyrv2g8_19a90c1cfbf8
tags: ["email triage", "inbox management", "thread classification", "reply drafting", "skill_view", "himalaya", "google-workspace", "observation"]
timestamp: 2026-12-22T14:01:16.328323+00:00
source: agentmemory
session_id: local-c1f22274debcec736bdf374a5a4276d53f2cd20f58f521b8af2e4929f86e1ec7
importance: 4
confidence: 1
---
# Summary

The skill_view tool returned the complete definition of the email-inbox-triage skill, which defines a bounded inbox triage workflow. It separates retrieval (owned by connector skills like himalaya and google-workspace) from triage logic, classifies threads into six dispositions, requires user approval before mutations, and verifies provider-confirmed results after execution.

## Facts
- Tool: skill_view, input name: email-inbox-triage, status: ok, duration: 801ms
- Skill description: Triage an inbox: prioritize threads, draft replies safely
- Tags: Email, Inbox, Triage, Replies, Productivity
- Related skills: himalaya, google-workspace
- Author: Ben Barclay (benbarclay), Hermes Agent; version 0.1.0; license MIT; platforms linux, macos, windows
- Six-step procedure: set inbox scope, retrieve complete threads, classify threads, draft replies, present approval batch, apply and verify
- Thread dispositions: urgent reply, reply, action without reply, waiting, reference, noise
- Task ID: cron:a9b330e497a5:4ae629df52b5422490ae4cb89ddef314

## Concepts
- email triage
- inbox management
- thread classification
- reply drafting
- skill_view
- himalaya
- google-workspace

_Importance: 4 · Confidence: 1_
