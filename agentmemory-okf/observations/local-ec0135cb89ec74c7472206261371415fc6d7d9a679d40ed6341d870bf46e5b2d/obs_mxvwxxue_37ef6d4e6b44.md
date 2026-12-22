---
type: FileRead
title: Google Workspace daily brief reference loaded
description: Skill reference for composing Gmail and Calendar morning briefs with safety and verification rules.
resource: agentmemory://observation/obs_mxvwxxue_37ef6d4e6b44
tags: ["Google Workspace", "Gmail", "Google Calendar", "daily brief", "timezone window", "calendar overlap detection", "email-meeting linkage", "bounded actions", "fileread"]
timestamp: 2026-12-20T14:00:09.863702+00:00
source: agentmemory
session_id: local-ec0135cb89ec74c7472206261371415fc6d7d9a679d40ed6341d870bf46e5b2d
importance: 3
confidence: 1
---
# Summary

The google-workspace skill reference for references/daily-brief.md was loaded, defining how to compose an action-oriented daily brief from Gmail and Google Calendar. It emphasizes precise timezone windows, complete calendar and bounded email context, careful mail-to-meeting linkage, and presenting optional actions before any mutation. This matters because it prevents false associations, missed conflicts, and unauthorized calendar or task changes.

## Facts
- The loaded reference is references/daily-brief.md for the google-workspace skill and defines a daily brief from Gmail and Google Calendar.
- The procedure starts by resolving the Google account, timezone, and target local day using an explicit half-open window [day_start, next_day_start) in the account timezone because account and machine timezones often differ.
- Calendar retrieval must cover all in-scope calendars, including accepted and tentative meetings, all-day events, travel/holds, location or video links, organizers, and attendee status; detect overlaps and unrealistic travel gaps between consecutive events.
- Calendar pagination must be complete, and declined or cancelled events must be excluded intentionally.
- Gmail retrieval must use a bounded recent window plus messages connected to meeting participants, subjects, projects, and explicit deadlines, with operators defined in gmail-search-syntax.md; read full relevant threads and avoid dumping every unread newsletter.
- Mail-to-meeting matching can use thread references, participant addresses, company/domain, event title, and project context; fuzzy matches are suggestions, not facts, and one shared keyword is not an association.
- The brief must extract promised documents, unanswered questions, pre-read links, and decisions needed, and each meeting must have preparation items or an explicit no-preparation-found result.
- Brief order is: Schedule at a glance; Conflicts and tight transitions; Meetings requiring preparation; Urgent mail and deadlines; Follow-ups owed by the user; Waiting on others; Data coverage or connector failures.
- Rank by consequence and time, not message count, and require each included item to have a clear preparation, deadline, conflict, or follow-up reason.
- Offer bounded actions such as draft replies, calendar holds, or tasks only after presenting them; a brief request is not authorization to mutate.
- Approved actions must be applied with the main skill commands and read back with a Google object ID or link and correct time or recipient.
- Pitfalls include mixing account and machine timezones, hiding all-day commitments below timed meetings, treating tentative meetings as confirmed, associating email to a meeting from one shared keyword alone, and creating calendar events when the user only requested a brief.
- Verification requires stating the day window and calendars covered or naming gaps, tracing every prep item, deadline, and conflict to a specific event or thread, and confirming no unapproved mutations occurred.

## Concepts
- Google Workspace
- Gmail
- Google Calendar
- daily brief
- timezone window
- calendar overlap detection
- email-meeting linkage
- bounded actions
- verification checklist

## Files
- `references/daily-brief.md`

_Importance: 3 · Confidence: 1_
