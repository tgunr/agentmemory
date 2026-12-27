---
type: FileRead
title: Viewed email-inbox-triage skill definition
description: Skill v0.1.0 by Ben Barclay (Hermes Agent), MIT license
resource: agentmemory://observation/obs_my0z4lvo_6160fc548f02
tags: ["email triage", "inbox zero", "thread classification", "reply drafting policy", "fileread"]
timestamp: 2026-12-24T03:00:11.076585+00:00
source: agentmemory
session_id: local-b3131be7675fdd47ae9f9303df6e82ccc79685c9971012085e697baf5a95facf
importance: 3
confidence: 1
---
# Summary

Viewed the email-inbox-triage skill, which defines a thread-aware inbox triage workflow with six dispositions and a six-step procedure. The skill delegates provider commands to himalaya/google-workspace connectors and defaults to read+draft mutations only. Content was truncated before the end.

## Facts
- Skill name: email-inbox-triage; description: "Triage an inbox: prioritize threads, draft replies safely."
- Tags: Email, Inbox, Triage, Replies, Productivity; related skills: himalaya, google-workspace
- Platforms: linux, macos, windows; version 0.1.0
- Six-step procedure: (1) set inbox scope, (2) retrieve complete threads, (3) classify each thread, (4) draft replies in thread context, (5) present approval batch, (6) apply and verify
- Six thread dispositions: urgent reply, reply, action without reply, waiting, reference, noise
- Default mutation boundary is read + draft only; send/delete require explicit approval
- Connector skills (himalaya, google-workspace) own provider commands; this skill owns prioritization and reply policy
- Output was truncated near the end (at "## Outpu")

## Concepts
- email triage
- inbox zero
- thread classification
- reply drafting policy

_Importance: 3 · Confidence: 1_
