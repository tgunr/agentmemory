---
type: CommandRun
title: Inspected Swift parseDue and applyPatch in reminders-kanban plugin
description: Ran grep on native/reminders-helper/Edit.swift in /home/davec/.hermes/plugins/reminders-kanban
resource: agentmemory://observation/obs_mxu5aghi_17d01c63f56b
tags: ["Swift", "EventKit EKReminder", "DateComponents parsing", "patch application", "iOS reminders plugin", "commandrun"]
timestamp: 2026-12-19T08:18:18.486102+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

A terminal command inspected Edit.swift in the reminders-kanban plugin to extract the parseDue date validation logic and the applyPatch reminder-editing logic. The output reveals strict validation rules for Gregorian date components and editable reminder fields, including a proof-mode title prefix requirement. This matters for understanding how reminders are created and modified via the native helper.

## Facts
- parseDue(_ value: Any) throws -> DateComponents? at Edit.swift:26 returns nil for NSNull, requires dictionary keys subset of [year, month, day, hour, minute, timeZone, calendar], calendar must be "gregorian", year 1900...9999, month and day required
- parseDue builds DateComponents with Gregorian calendar; optional hour/minute/timeZone validated with hour 0...23, minute 0...59, and TimeZone(identifier:) lookup
- applyPatch(_ patch: [String: Any], _ r: EKReminder, _ store: EKEventStore) throws at Edit.swift:57 restricts patch keys to [title, notes, priority, due, calendarId]
- applyPatch title case requires value as String with prefix "[RK-02] " else throws "RK-02 title required during proof"
- applyPatch notes accepts String or NSNull; priority must be NSNumber (not CFBoolean) with doubleValue == intValue and allowed set includes [0, 1, 5, 9]; output was truncated
- Tool call succeeded: status ok, duration 231 ms, no error

## Concepts
- Swift
- EventKit EKReminder
- DateComponents parsing
- patch application
- iOS reminders plugin

## Files
- `/home/davec/.hermes/plugins/reminders-kanban/native/reminders-helper/Edit.swift`

_Importance: 4 · Confidence: 1_
