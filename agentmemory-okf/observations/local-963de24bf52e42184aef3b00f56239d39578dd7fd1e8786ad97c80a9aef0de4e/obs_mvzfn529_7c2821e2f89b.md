---
type: file_edit
title: Add per-session Hermes Reminders with deep links
description: Patched unfinished_session_audit.py to generate one reminder per unfinished Hermes session with a desktop deep link.
resource: agentmemory://observation/obs_mvzfn529_7c2821e2f89b
tags: ["Python script editing", "AppleScript and osascript automation", "Apple Reminders integration", "hermes:// deep linking", "Hermes session resume", "file_edit"]
timestamp: 2026-11-02T15:47:32.571197+00:00
source: agentmemory
session_id: local-963de24bf52e42184aef3b00f56239d39578dd7fd1e8786ad97c80a9aef0de4e
importance: 7
confidence: 1
---
# Summary

The patch upgrades the unfinished-session audit script so each incomplete Hermes session gets a clickable desktop deep link and its own Reminders entry. It replaces the previous single summary reminder with per-session reminders that carry both a hermes:// link and a CLI resume command, making it easier to jump back and resume each conversation.

## Facts
- Patch succeeded on /Users/davec/.hermes/scripts/unfinished_session_audit.py.
- Added deep_link(sid) returning a hermes://open/ URL by percent-encoding the session id with urllib.parse.quote(sid, safe="") for the Hermes desktop app; the docstring says the handler normalizes to the same hash-router session route as a sidebar click so the app resumes the chat and reattaches the gateway stream.
- build_notes now appends each finding's session id and deep link while keeping the existing count and summary header.
- Added reminder_items(findings) producing (name, body, url) tuples; names use "Unfinished Hermes: title [profile]" and bodies include profile, session id, source, message count, last date, last assistant message, deep link, and CLI resume command "hermes -r sid".
- One reminder per session is used because each reminder has exactly one url field, enabling a one-click jump back to that session.
- create_reminder now creates or replaces one reminder per unfinished session instead of a single digest reminder.
- Implementation uses osascript/AppleScript with the Reminders app; osascript is the TCC-granted Reminders bridge, unlike the remindctl binary, and data is passed via environment variables such as HM_LIST, HM_COUNT, HM_YEAR, HM_MONTH, HM_DAY, and indexed HM_TITLE_n, HM_BODY_n, and HM_URL_n read with system attribute so quotes, newlines, and backslashes are passed safely.
- The AppleScript creates the target list if missing, deletes existing reminders whose name begins with "Unfinished Hermes", sets a due time of 2:00 AM on today's date, and adds one reminder per finding with its deep link as url.

## Concepts
- Python script editing
- AppleScript and osascript automation
- Apple Reminders integration
- hermes:// deep linking
- Hermes session resume

## Files
- `/Users/davec/.hermes/scripts/unfinished_session_audit.py`

_Importance: 7 · Confidence: 1_
