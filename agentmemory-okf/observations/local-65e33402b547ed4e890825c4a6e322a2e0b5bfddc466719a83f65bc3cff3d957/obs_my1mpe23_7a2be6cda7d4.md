---
type: Observation
title: Loaded google-workspace daily-brief reference
description: Skill reference defining the Gmail + Calendar daily brief procedure, likely for a scheduled cron job
resource: agentmemory://observation/obs_my1mpe23_7a2be6cda7d4
tags: ["Google Workspace", "Gmail search syntax", "Google Calendar event handling", "daily brief composition", "timezone-aware date windows", "approval-based mutations", "skill reference loading", "cron scheduled task", "observation"]
timestamp: 2026-12-24T14:00:11.883533+00:00
source: agentmemory
session_id: local-65e33402b547ed4e890825c4a6e322a2e0b5bfddc466719a83f65bc3cff3d957
importance: 5
confidence: 1
---
# Summary

A scheduled task loaded the google-workspace skill reference for daily briefs, which defines a six-step Gmail plus Calendar composition procedure. The key constraints are explicit half-open time windows in the account timezone, careful mail-to-meeting matching, and no calendar or reply mutations without presentation and approval. This matters because a cron job must produce a brief safely without inadvertently modifying the user's calendar or inbox.

## Facts
- Reference file references/daily-brief.md belongs to the google-workspace skill; the main SKILL.md owns the commands while this reference owns brief composition, credited to Ben Barclay (benbarclay).
- Step 1 requires confirming Google account, timezone, and target local day using an explicit half-open window [day_start, next_day_start) in the account timezone, since account and machine timezones often differ; done when exact UTC and local window are stated.
- Step 2 fetches all calendars in scope including accepted and tentative meetings, all-day events, travel/holds, location/video links, organizers, and attendee status; detect overlaps and unrealistic travel gaps; exclude declined/cancelled events intentionally and paginate fully.
- Step 3 searches Gmail over a bounded recent window plus messages tied to meeting participants, subjects, projects, and explicit deadlines using gmail-search-syntax.md operators, reading full relevant threads and excluding irrelevant newsletters.
- Step 4 links mail to meetings by thread references, participant addresses, company/domain, event title, and project context; fuzzy matches are suggestions only, not facts, and each meeting needs either prep items or an explicit "no preparation found".
- Step 5 builds the brief in this order: Schedule at a glance, Conflicts and tight transitions, Meetings requiring preparation, Urgent mail and deadlines, Follow-ups owed by the user, Waiting on others, Data coverage or connector failures; rank by consequence and time, not message count.
- Step 6 offers bounded actions (draft replies, calendar holds, tasks) only after presenting them, since a brief request is not authorization to mutate; approved writes are applied with the main skill commands and read back, with every mutation needing a Google object ID/link and correct time/recipient.
- Pitfalls: mixing account and machine timezone, hiding all-day commitments below timed meetings, treating tentative meetings as confirmed, associating an email to a meeting from one shared keyword alone, and creating calendar events when only a brief was requested.
- Verification checklist requires stating the day window and calendars covered (or naming gaps), tracing every prep item, deadline, and conflict to a specific event or thread, and confirming no mutation without presentation and approval plus read-back of approved writes.

## Concepts
- Google Workspace
- Gmail search syntax
- Google Calendar event handling
- daily brief composition
- timezone-aware date windows
- approval-based mutations
- skill reference loading
- cron scheduled task

## Files
- `references/daily-brief.md`

_Importance: 5 · Confidence: 1_
