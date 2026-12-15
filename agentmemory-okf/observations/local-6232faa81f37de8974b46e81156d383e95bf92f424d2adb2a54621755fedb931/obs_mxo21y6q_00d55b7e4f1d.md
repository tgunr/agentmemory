---
type: FileRead
title: Read Cron Job Output: email-inbox-triage
description: Inspecting the definition of the email-inbox-triage skill
resource: agentmemory://observation/obs_mxo21y6q_00d55b7e4f1d
tags: ["skill definition", "email triage", "inbox management", "thread classification", "fileread"]
timestamp: 2026-12-15T02:01:05.618760+00:00
source: agentmemory
session_id: local-6232faa81f37de8974b46e81156d383e95bf92f424d2adb2a54621755fedb931
importance: 5
confidence: 1
---
# Summary

The user read a cron job output log containing the full specification for the 'email-inbox-triage' skill. This skill provides a structured procedure for inbox management, classification, and drafting replies using specific dispositions.

## Facts
- Skill name: email-inbox-triage
- Purpose: Triage inboxes, prioritize threads, and draft replies safely.
- Dependencies: Uses connector skills 'himalaya' and 'google-workspace'.
- Dispositions: urgent reply, reply, action without reply, waiting, reference, noise.
- Safety policy: Defaults to read + draft; does not imply permission to send or delete.

## Concepts
- skill definition
- email triage
- inbox management
- thread classification

## Files
- `~/.hermes/cron/output/4146a8cc1cca/2026-12-14_19-31-26.md`

_Importance: 5 · Confidence: 1_
