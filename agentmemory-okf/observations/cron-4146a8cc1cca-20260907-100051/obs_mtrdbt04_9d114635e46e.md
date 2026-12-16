---
type: discovery
title: Skill Discovery: email-inbox-triage
description: View definition for email triage and management skill
resource: agentmemory://observation/obs_mtrdbt04_9d114635e46e
tags: ["email triage", "thread classification", "inbox management", "approval batching", "discovery"]
timestamp: 2026-09-07T15:01:10.417532+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_100051
importance: 5
confidence: 1
---
# Summary

The agent inspected the 'email-inbox-triage' skill to understand its capabilities and workflow. This skill provides a high-level orchestration for managing email inboxes by classifying threads and preparing batches of actions for user approval.

## Facts
- Skill name: email-inbox-triage (v0.1.0)
- Depends on connector skills: himalaya, google-workspace
- Primary function: Prioritize threads, classify dispositions, and draft replies
- Core dispositions: urgent reply, reply, action without reply, waiting, reference, noise
- Safety policy: Defaults to read + draft; explicit permission required for send/delete

## Concepts
- email triage
- thread classification
- inbox management
- approval batching

## Files
- `email-inbox-triage`

_Importance: 5 · Confidence: 1_
