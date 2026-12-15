---
type: discovery
title: Discovery of email-inbox-triage skill definition
description: Reviewing skill specifications for inbox management
resource: agentmemory://observation/obs_mt7b0qng_25711afc3dbd
tags: ["email triage workflow", "thread-aware prioritization", "approval batching", "email-inbox-triage", "discovery"]
timestamp: 2026-08-24T14:01:11.399372+00:00
source: agentmemory
session_id: cron_d83aeb5238b5_20260824_090021
importance: 5
confidence: 1
---
# Summary

The user retrieved the definition of the 'email-inbox-triage' skill. This skill provides a structured framework for managing email threads, emphasizing a 'read + draft' default policy and a multi-step classification/approval workflow.

## Facts
- Skill name: email-inbox-triage (v0.1.0)
- Primary goal: Triage inbox threads, prioritize, and draft replies.
- Required connector skills: himalaya, google-workspace.
- Six-step procedure: Set scope, Retrieve threads, Classify threads, Draft replies, Present approval batch, Apply and verify.
- Classification dispositions: urgent reply, reply, action without reply, waiting, reference, noise.

## Concepts
- email triage workflow
- thread-aware prioritization
- approval batching
- email-inbox-triage

## Files
- `@session:default/cron_4146a8cc1cca_20260824_083021`

_Importance: 5 · Confidence: 1_
