---
type: Observation
title: skill_view retrieved email-inbox-triage skill documentation
description: Hermes Agent skill metadata and procedure lookup
resource: agentmemory://observation/obs_my036gz5_ef799bcaf53f
tags: ["skill_view", "email-inbox-triage", "inbox triage workflow", "thread-aware prioritization", "reply draft approval batch", "himalaya", "google-workspace", "observation"]
timestamp: 2026-12-23T12:05:50.321344+00:00
source: agentmemory
session_id: local-edeb36a47b1e002cc900041a1d95a01252a25fed5fe99560370756bd4cc98dae
importance: 4
confidence: 1
---
# Summary

The post_tool_call hook recorded a successful skill_view call for the email-inbox-triage skill. The skill defines a bounded inbox triage workflow with explicit read/draft defaults and six disposition categories, delegating provider commands to connector skills like himalaya and google-workspace.

## Facts
- skill_view returned success for email-inbox-triage version 0.1.0
- Description: Triage an inbox: prioritize threads, draft replies safely
- Tags: Email, Inbox, Triage, Replies, Productivity
- Related connector skills: himalaya, google-workspace
- Author: Ben Barclay (benbarclay), Hermes Agent; license: MIT; platforms: linux, macos, windows
- Default mutation boundary is read + draft only; send/delete require explicit approval
- Procedure defines six steps: scope, retrieve complete threads, classify dispositions, draft replies, approval batch, apply and verify
- Thread dispositions: urgent reply, reply, action without reply, waiting, reference, noise
- task_id: cron:3ab5b1d9245e:4603b3aff5e742cb8fa191b00372567e

## Concepts
- skill_view
- email-inbox-triage
- inbox triage workflow
- thread-aware prioritization
- reply draft approval batch
- himalaya
- google-workspace

_Importance: 4 · Confidence: 1_
