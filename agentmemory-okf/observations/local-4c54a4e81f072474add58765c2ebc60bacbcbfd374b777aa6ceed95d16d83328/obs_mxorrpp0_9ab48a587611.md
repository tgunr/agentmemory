---
type: FileRead
title: Read google-workspace skill reference
description: Loading procedure for daily brief composition
resource: agentmemory://observation/obs_mxorrpp0_9ab48a587611
tags: ["daily brief composition", "timezone synchronization", "email-calendar linking", "bounded actions", "google-workspace", "fileread"]
timestamp: 2026-12-15T14:00:58.068969+00:00
source: agentmemory
session_id: local-4c54a4e81f072474add58765c2ebc60bacbcbfd374b777aa6ceed95d16d83328
importance: 5
confidence: 1
---
# Summary

The agent retrieved the detailed operational procedure for the Google Workspace daily brief skill. This document outlines the specific logic for matching emails to calendar events and the mandatory safety checks for timezone handling and mutation authorization.

## Facts
- The skill 'google-workspace' uses 'references/daily-brief.md' to define its procedure.
- Procedure involves resolving identity/timezone, fetching calendar events, fetching relevant Gmail threads, linking mail to meetings, and building a prioritized brief.
- Key constraint: Must use a half-open window [day_start, next_day_start) to avoid timezone confusion between account and machine.
- Constraint: Do not mutate data (draft replies, create holds) without explicit user approval after presentation.
- Brief structure: Schedule, Conflicts, Meeting Prep, Urgent Mail/Deadlines, Follow-ups owed, Waiting on others, and Data coverage errors.

## Concepts
- daily brief composition
- timezone synchronization
- email-calendar linking
- bounded actions
- google-workspace

## Files
- `references/daily-brief.md`

_Importance: 5 · Confidence: 1_
