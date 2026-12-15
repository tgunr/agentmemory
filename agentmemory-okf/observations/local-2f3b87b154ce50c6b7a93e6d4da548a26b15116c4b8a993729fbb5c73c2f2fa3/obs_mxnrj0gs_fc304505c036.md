---
type: FileRead
title: Read Cron Job Output: email-inbox-triage skill definition
description: Examining the 'email-inbox-triage' skill specification from a cron log
resource: agentmemory://observation/obs_mxnrj0gs_fc304505c036
tags: ["email triage", "thread-aware prioritization", "skill-based architecture", "email-inbox-triage", "fileread"]
timestamp: 2026-12-14T21:06:25.948281+00:00
source: agentmemory
session_id: local-2f3b87b154ce50c6b7a93e6d4da548a26b15116c4b8a993729fbb5c73c2f2fa3
importance: 5
confidence: 1
---
# Summary

The user read a cron job output file containing the full documentation and procedure for the 'email-inbox-triage' skill. This skill provides a framework for managing an inbox by classifying threads and preparing drafts for user approval.

## Facts
- The skill 'email-inbox-triage' is version 0.1.0 by Ben Barclay.
- It is designed to prioritize threads and draft replies safely.
- It relies on connector skills: 'himalaya' and 'google-workspace'.
- Standard dispositions include: urgent reply, reply, action without reply, waiting, reference, and noise.
- The skill follows a 6-step procedure: Set scope, Retrieve threads, Classify, Draft replies, Present approval batch, and Apply/verify.

## Concepts
- email triage
- thread-aware prioritization
- skill-based architecture
- email-inbox-triage

## Files
- `~/.hermes/cron/output/4146a8cc1cca/2026-12-14_14-33-27.md`

_Importance: 5 · Confidence: 1_
