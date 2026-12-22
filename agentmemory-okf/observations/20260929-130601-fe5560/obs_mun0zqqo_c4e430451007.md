---
type: CommandRun
title: Grep for notification emit patterns in session_notifications.py
description: Searched _emit and notification.show usages via execute_code
resource: agentmemory://observation/obs_mun0zqqo_c4e430451007
tags: ["notification event emission", "TUI gateway session notifications", "render_notification callback pattern", "commandrun"]
timestamp: 2026-09-29T18:44:29.851604+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Executed a Python subprocess grep to locate notification emission and message rendering patterns in session_notifications.py. The results map out where _emit is called for message.start, status.update (loop/heartbeat/process), terminal.close, and where render_notification and desktop_ui.set_emitter are wired up, providing a surface map of the TUI notification system.

## Facts
- Grep pattern targeted _emit(\|notification.show\|message\. in /Users/davec/.hermes/hermes-agent/tui_gateway/session_notifications.py
- Matched lines include 162-166 (_emit("message.start"), render_notification), 176 (_emit("status.update", loop)), 252 (_emit heartbeat status), 294 (_emit("message.start")), 440 and 549 (render_notification with status.update process), 810-817 (process_registry output/close hooks and desktop_ui emitter setup)
- exit_code 0, stdout 939 bytes, no truncation
- SyntaxWarning raised: "\|" is an invalid escape sequence in the grep pattern string

## Concepts
- notification event emission
- TUI gateway session notifications
- render_notification callback pattern

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_notifications.py`

_Importance: 4 · Confidence: 1_
