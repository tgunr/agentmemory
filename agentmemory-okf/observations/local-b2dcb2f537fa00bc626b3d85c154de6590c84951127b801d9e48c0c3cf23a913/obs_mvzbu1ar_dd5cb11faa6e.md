---
type: discovery
title: Loaded weekly-review-planning skill
description: Skill for a bounded weekly reset covering commitments, stalled work, calendar, tasks, notes, and inbox triage
resource: agentmemory://observation/obs_mvzbu1ar_dd5cb11faa6e
tags: ["weekly review planning", "task and project reconciliation", "calendar capacity planning", "inbox triage and next actions", "waiting items and follow-up scheduling", "approved writes and read-back verification", "discovery"]
timestamp: 2026-11-02T14:00:55.824070+00:00
source: agentmemory
session_id: local-b2dcb2f537fa00bc626b3d85c154de6590c84951127b801d9e48c0c3cf23a913
importance: 5
confidence: 1
---
# Summary

The agent loaded the weekly-review-planning skill to define a repeatable weekly reset rather than a generic productivity method. The skill specifies a bounded review across calendar, task and project stores, notes, and email, with explicit approval gates before writes and verification of changes. This matters because it provides a structured workflow for commitments, stalled work, follow-ups, and capacity-aware planning.

## Facts
- The skill is named weekly-review-planning, version 0.1.0, authored by Ben Barclay (benbarclay) for Hermes Agent, MIT licensed, and supports linux, macos, and windows.
- Its description is a weekly reset of commitments, stalled work, and the next-week plan; tags include Weekly-Review, Planning, Tasks, Calendar, and Productivity.
- Related skills are obsidian, notion, airtable, google-workspace, and email-inbox-triage; it is not for daily briefs or single-inbox triage.
- The skill notes it is a concrete recurring task and the weekly-review Automation Blueprint schedules it as a cron job.
- The procedure sets systems and window with timezone, review period, planning horizon, authoritative task/project store, calendars, inboxes, allowed writes, and a declared source-of-truth winner; default to recommendations and drafts rather than mutations.
- It reviews calendar evidence for the completed week and next 1-2 weeks, clears capture inboxes by converting items into next action, project, waiting, scheduled, someday, reference, archive, or delete proposals without unapproved mutation.
- It reconciles active projects by desired outcome, next action, owner, deadline, blocker, last meaningful activity, and source link, and flags missing next actions, missed dates, duplicates, or contradictory status.
- It reviews waiting items and commitments, proposes follow-ups with dates and channels, and does not treat silence as completion; then builds a capacity-aware plan using fixed calendar load, selected weekly outcomes, near-term next actions, ranking by consequence, deadline, dependency, and effort, and names deferred work.
- Approved updates include task/project updates, calendar holds, archiving processed items, and drafted follow-ups; every changed record must be read back from the provider and verified against the review summary.
- Required output shape: wins and completed commitments; overdue or at risk; waiting and follow-ups; stalled or ambiguous projects; next-week outcomes and calendar constraints; proposed updates awaiting approval; and coverage gaps.
- Stated pitfalls include planning from tasks without calendar capacity, carrying every unfinished item forward as high priority, marking projects active with no next action, silently deleting or rescheduling personal commitments, and treating silence from others as completion.

## Concepts
- weekly review planning
- task and project reconciliation
- calendar capacity planning
- inbox triage and next actions
- waiting items and follow-up scheduling
- approved writes and read-back verification

_Importance: 5 · Confidence: 1_
