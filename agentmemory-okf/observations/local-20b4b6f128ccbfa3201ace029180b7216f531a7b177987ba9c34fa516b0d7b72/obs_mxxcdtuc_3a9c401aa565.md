---
type: FileRead
title: Read google-workspace daily-brief reference
description: Loaded references/daily-brief.md from skill_view
resource: agentmemory://observation/obs_mxxcdtuc_3a9c401aa565
tags: ["daily brief", "Gmail and Calendar integration", "email-to-meeting linking", "timezone handling", "fileread"]
timestamp: 2026-12-21T14:00:11.604640+00:00
source: agentmemory
session_id: local-20b4b6f128ccbfa3201ace029180b7216f531a7b177987ba9c34fa516b0d7b72
importance: 3
confidence: 1
---
# Summary

The agent retrieved the google-workspace skill's daily-brief reference, which documents the procedure for composing an action-oriented morning/next-day brief from Gmail and Google Calendar. It specifies a six-step workflow, brief section ordering, common pitfalls, and verification criteria.

## Facts
- Tool skill_view read file references/daily-brief.md from skill google-workspace; success true, no error
- File defines 6-step daily brief procedure: resolve day/identity, fetch calendar events, fetch relevant Gmail threads, link mail to meetings, build brief, offer bounded actions
- Brief ordering: schedule at a glance, conflicts/tight transitions, meetings requiring prep, urgent mail/deadlines, follow-ups owed, waiting on others, data coverage/connector failures
- Pitfalls: timezone mismatch, hiding all-day events, treating tentative as confirmed, single-keyword mail-meeting association, mutating without approval
- Verification requires stated day window/calendars, traceable prep/deadline/conflict items, no mutation without approval

## Concepts
- daily brief
- Gmail and Calendar integration
- email-to-meeting linking
- timezone handling

## Files
- `references/daily-brief.md`

_Importance: 3 · Confidence: 1_
