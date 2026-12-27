---
type: discovery
title: Viewed email-inbox-triage skill definition
description: skill_view tool returned skill metadata and procedure
resource: agentmemory://observation/obs_my079ib6_f7e0bb77d145
tags: ["email triage", "skill definition", "inbox management", "thread-aware prioritization", "approval batch", "connector skills", "discovery"]
timestamp: 2026-12-23T14:00:10.482378+00:00
source: agentmemory
session_id: local-110f57d629d55910ea800db87fedd0b011fb96e375ca4f28f0b65878edb19ff6
importance: 3
confidence: 1
---
# Summary

The agent invoked skill_view to inspect the email-inbox-triage skill. The skill defines a bounded, thread-aware email triage procedure with explicit disposition categories and an approval-before-mutation model, delegating provider actions to connector skills such as himalaya and google-workspace.

## Facts
- Skill name: email-inbox-triage, version 0.1.0, license MIT
- Author: Ben Barclay (benbarclay), Hermes Agent
- Platforms: linux, macos, windows
- Tags: Email, Inbox, Triage, Replies, Productivity
- Related skills: himalaya, google-workspace (connector skills own provider commands)
- Default mutation boundary: read + draft only, not send/delete
- Six-step procedure: set scope, retrieve complete threads, classify dispositions, draft replies, present approval batch, apply and verify
- Dispositions: urgent reply, reply, action without reply, waiting, reference, noise
- Tool call status: ok, duration 278ms, task_id cron:a9b330e497a5:1983e55f90c544d9ae73f27f545c541f

## Concepts
- email triage
- skill definition
- inbox management
- thread-aware prioritization
- approval batch
- connector skills

## Files
- `skill:email-inbox-triage`

_Importance: 3 · Confidence: 1_
