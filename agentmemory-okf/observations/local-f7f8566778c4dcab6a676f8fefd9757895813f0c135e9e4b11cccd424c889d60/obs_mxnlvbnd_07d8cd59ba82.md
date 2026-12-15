---
type: FileRead
title: Read google-workspace skill reference
description: Loading daily-brief.md for task execution
resource: agentmemory://observation/obs_mxnlvbnd_07d8cd59ba82
tags: ["workflow automation", "timezone awareness", "context linking", "bounded actions", "google-workspace", "fileread"]
timestamp: 2026-12-14T18:28:02.617361+00:00
source: agentmemory
session_id: local-f7f8566778c4dcab6a676f8fefd9757895813f0c135e9e4b11cccd424c889d60
importance: 5
confidence: 1
---
# Summary

The tool retrieved the procedural documentation for the google-workspace skill. This document outlines the logic for composing a morning brief, ensuring timezone accuracy and linking email context to calendar events.

## Facts
- The reference file defines a procedure for generating a "Daily Brief" using Gmail and Google Calendar.
- Key procedure steps: Resolve day/identity with timezone awareness, fetch calendar events, fetch relevant Gmail threads, link mail to meetings, build brief in a specific order, and offer bounded actions.
- The brief structure must include: Schedule, Conflicts, Meetings requiring prep, Urgent mail/deadlines, Follow-ups owed, Waiting on others, and Data coverage/failures.
- Critical constraint: Do not mutate (write) any data without explicit user approval after presenting the brief.

## Concepts
- workflow automation
- timezone awareness
- context linking
- bounded actions
- google-workspace

## Files
- `references/daily-brief.md`

_Importance: 5 · Confidence: 1_
