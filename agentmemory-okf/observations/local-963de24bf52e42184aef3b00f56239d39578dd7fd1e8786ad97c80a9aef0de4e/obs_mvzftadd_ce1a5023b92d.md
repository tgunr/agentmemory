---
type: Observation
title: Update session hygiene documentation
description: Patching skill 'hermes-session-hygiene' with implementation details
resource: agentmemory://observation/obs_mvzftadd_ce1a5023b92d
tags: ["deep linking", "AppleScript limitations", "cron job automation", "session hygiene", "session-hygiene", "observation"]
timestamp: 2026-11-02T15:52:19.388820+00:00
source: agentmemory
session_id: local-963de24bf52e42184aef3b00f56239d39578dd7fd1e8786ad97c80a9aef0de4e
importance: 5
confidence: 1
---
# Summary

Updated the documentation for the session hygiene skill to include critical technical implementation details. This includes specific deep link formats, AppleScript workarounds for the Reminders API, and noise filtering logic for the audit script.

## Facts
- The production scanner script is located at `~/.hermes/scripts/unfinished_session_audit.py`
- Scanner runs daily via cron `0 2 * * *`
- Reminders must include a full session ID and deep links: `hermes://open/<session-id>` and `hermes -r <id>`
- AppleScript limitation: Reminders sdef lacks a `url` property; links must be placed in the `body` to be clickable
- Deduplication logic uses the name prefix `Unfinished Hermes`
- Noise filters exclude sessions with `msgs <= 1` and specific aux-call prompts (e.g., "Write a single concise git commit message")

## Concepts
- deep linking
- AppleScript limitations
- cron job automation
- session hygiene
- session-hygiene

## Files
- `~/.hermes/scripts/unfinished_session_audit.py`

_Importance: 5 · Confidence: 1_
