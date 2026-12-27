---
type: FileRead
title: Loaded google-workspace daily brief reference
description: Skill reference for composing Gmail and Calendar briefs with approval-bounded actions
resource: agentmemory://observation/obs_my1mq1gx_9a70740959ce
tags: ["Google Workspace", "Gmail search", "Google Calendar", "daily brief", "timezone handling", "meeting preparation", "action-oriented brief", "mutation approval", "fileread"]
timestamp: 2026-12-24T14:00:42.225532+00:00
source: agentmemory
session_id: local-16ea23640c01124a7a3cf931bd2a84000df3b5864cda064a19da20bba6e73aeb
importance: 3
confidence: 1
---
# Summary

The agent loaded the google-workspace skill reference at references/daily-brief.md. It defines a procedure for producing an action-oriented daily brief from Gmail and Google Calendar, including timezone-aware day windows, calendar and Gmail retrieval, mail-meeting matching, brief composition, and bounded post-approval actions. It matters because it constrains behavior around timezones, meeting preparation, evidence traceability, and avoiding unauthorized mutations.

## Facts
- A successful skill_view loaded the google-workspace skill reference at references/daily-brief.md.
- The reference defines an action-oriented daily brief from Gmail and Google Calendar for morning or next-day preparation, deadlines, and conflicts.
- Step 1 requires confirming the Google account, timezone, and target local day using an explicit half-open window [day_start, next_day_start) in the account timezone, not vague today filters.
- Step 2 requires retrieving all calendars in scope with accepted and tentative meetings, all-day events, travel or holds, location or video links, organizers, attendee status, overlaps, and unrealistic travel gaps; pagination must complete and declined or cancelled events must be excluded intentionally.
- Step 3 requires bounded recent Gmail search plus messages connected to meeting participants, subjects, projects, and explicit deadlines, using gmail-search-syntax.md operators, reading full relevant threads and avoiding every unread newsletter.
- Step 4 links mail to meetings by thread references, participant addresses, company or domain, event title, and project context; fuzzy matches are suggestions only and one shared keyword is not an association.
- Step 5 orders the brief as schedule at a glance, conflicts and tight transitions, meetings requiring preparation, urgent mail and deadlines, follow-ups owed by the user, waiting on others, and data coverage or connector failures, ranked by consequence and time.
- Step 6 allows bounded actions such as drafting replies, creating calendar holds, or adding tasks only after presenting them; a brief request is not authorization to mutate, and approved actions must be read back with a Google object ID or link and correct time or recipient.
- Documented pitfalls include mixing account and machine timezones, hiding all-day commitments below timed meetings, treating tentative meetings as confirmed, associating email by one shared keyword, and creating calendar events when only a brief was requested.
- Verification requires stating the day window and calendars covered or naming gaps, tracing every prep item, deadline, and conflict to a specific event or thread, and confirming no mutation occurred without presentation and approval with approved writes read back.
- The reference credits workflow contribution by Ben Barclay.

## Concepts
- Google Workspace
- Gmail search
- Google Calendar
- daily brief
- timezone handling
- meeting preparation
- action-oriented brief
- mutation approval

## Files
- `references/daily-brief.md`

_Importance: 3 · Confidence: 1_
