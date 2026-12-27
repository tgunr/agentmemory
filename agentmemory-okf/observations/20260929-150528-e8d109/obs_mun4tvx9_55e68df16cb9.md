---
type: FileRead
title: Inspect en.ts i18n tail: webhooks and projectSwitcher sections
description: Read-only line-range dump of English translation file
resource: agentmemory://observation/obs_mun4tvx9_55e68df16cb9
tags: ["i18n", "translation keys", "webhooks", "fileread"]
timestamp: 2026-09-29T20:31:55.098335+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 2
confidence: 1
---
# Summary

A Python script printed two line ranges of the English i18n module to inspect the end of the webhooks section and the projectSwitcher/status/remoteOverride sections. The dump confirms the structure and exact key names present in the file at those locations.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts
- Lines 3100-3120 contain webhook subscription i18n keys (deleting, deleted, deleteTitle, deleteDescPrefix/Suffix, deleteFailed, toggleFailed, newSubscription, restart*, enabledRestarting, all, deliverOnly, createdTitle, createdSecretHint, webhookUrl, secretOnce, done)
- Lines 3189-3206 contain projectSwitcher block (title, allProjects, newProject), status block (unread, needsInput, working), and remoteOverride block (menuItem, badge, title)
- Inspection was read-only; no modifications made

## Concepts
- i18n
- translation keys
- webhooks

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 2 · Confidence: 1_
