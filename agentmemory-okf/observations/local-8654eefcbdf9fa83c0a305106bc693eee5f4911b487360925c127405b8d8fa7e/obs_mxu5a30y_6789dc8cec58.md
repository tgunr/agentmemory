---
type: CommandRun
title: Grep of humanCreate function in Human.swift
description: reminders-kanban plugin native helper inspection
resource: agentmemory://observation/obs_mxu5a30y_6789dc8cec58
tags: ["Swift", "EventKit", "EKReminder", "reminder creation", "verification pattern", "commandrun"]
timestamp: 2026-12-19T08:18:01.042202+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

A terminal grep command inspected Human.swift in the reminders-kanban plugin to examine the humanCreate implementation. The output revealed the Swift function that creates EventKit reminders from request fields, including input validation, patch application, date component normalization, and post-save verification. This matters because it exposes the core reminder creation logic and its consistency safeguards.

## Facts
- Command ran in /home/davec/.hermes/plugins/reminders-kanban searching for 'func humanCreate' in native/reminders-helper/*.swift
- humanCreate defined at Human.swift line 37, signature: func humanCreate(_ request: [String: Any], _ store: EKEventStore) throws -> Any
- Validates title is String and calendarId exists, throws HelperError.badRequest("Title and list required") if missing
- Creates EKReminder, assigns calendar via proofList(id, store), applies humanPatch(fields, r, store)
- Normalizes startDateComponents: zeroes hour/minute/second if hour is nil, else sets isLeapMonth = false
- Verifies creation by comparing snapshot against saveAndRead result, ignoring id/externalId/created/modified keys; throws HelperError.uncertain("Create verification failed") on mismatch
- humanFixture function also visible starting at Human.swift line 57 for test fixture creation

## Concepts
- Swift
- EventKit
- EKReminder
- reminder creation
- verification pattern

## Files
- `native/reminders-helper/Human.swift`

_Importance: 4 · Confidence: 1_
