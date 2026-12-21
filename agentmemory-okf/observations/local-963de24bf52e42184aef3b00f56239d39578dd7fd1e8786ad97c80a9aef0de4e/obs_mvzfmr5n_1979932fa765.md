---
type: conversation
title: User chose one reminder per session for digest reminders
description: Clarify tool asked how to shape digest reminder given single URL field limitation
resource: agentmemory://observation/obs_mvzfmr5n_1979932fa765
tags: ["digest reminder formatting", "hermes:// deep links", "session-based reminders", "conversation"]
timestamp: 2026-11-02T15:47:14.552565+00:00
source: agentmemory
session_id: local-963de24bf52e42184aef3b00f56239d39578dd7fd1e8786ad97c80a9aef0de4e
importance: 5
confidence: 1
---
# Summary

The clarify tool presented a design decision about how to shape digest reminders given that the reminder's URL field can only point to one session. The user chose to create one reminder per session, keeping today's tab structure with each reminder having a clickable hermes:// link and the session ID, rather than a single daily digest listing all session IDs.

## Facts
- The digest reminder only has one URL field, so a clickable 'open in Hermes' link can point at only one session
- Option A: One reminder per session, keeps today's tab, each has a clickable hermes:// link + the ID
- Option B: Keep single daily digest, list session IDs on each line, set reminder URL field to first session
- User selected Option A: One reminder per session
- Clarify outcome: submitted, status: answered

## Concepts
- digest reminder formatting
- hermes:// deep links
- session-based reminders

_Importance: 5 · Confidence: 1_
