---
type: discovery
title: Skill Discovery: email-inbox-triage
description: Detailed specification for the email triage skill
resource: agentmemory://observation/obs_mw3m5ec1_f158fd96b0ef
tags: ["email triage", "inbox zero", "thread-aware prioritization", "mutation boundary", "approval batching", "discovery"]
timestamp: 2026-11-05T14:00:46.799094+00:00
source: agentmemory
session_id: local-fdb2decc6e9bdae7cfbd3b82c602bcfafaea29bef444d72b4ed91b255d85127f
importance: 5
confidence: 1
---
# Summary

The agent retrieved the full definition of the `email-inbox-triage` skill. This skill provides a structured workflow for managing email inboxes, emphasizing safety, thread-aware prioritization, and explicit user approval before mutations like sending or deleting.

## Facts
- Skill name: email-inbox-triage (v0.1.0)
- Purpose: Prioritize threads and draft safe replies by treating the inbox as a bounded queue of decisions.
- Dependencies: Relies on `himalaya` or `google-workspace` connector skills for provider commands.
- Classification dispositions: urgent reply, reply, action without reply, waiting, reference, noise.
- Safety policy: Defaults to read + draft; does not imply permission to send or delete without explicit approval.
- Key procedure: Set scope, retrieve complete threads, classify, draft replies, present approval batch, and verify.

## Concepts
- email triage
- inbox zero
- thread-aware prioritization
- mutation boundary
- approval batching

_Importance: 5 · Confidence: 1_
