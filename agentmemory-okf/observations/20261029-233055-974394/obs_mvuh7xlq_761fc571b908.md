---
type: CommandRun
title: Inspect session store exports and project store section
description: Terminal grep and sed in desktop src store
resource: agentmemory://observation/obs_mvuh7xlq_761fc571b908
tags: ["source inspection", "session store", "project store", "commandrun"]
timestamp: 2026-10-30T04:32:51.418964+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 2
confidence: 1
---
# Summary

Inspected source exports and a project store section to locate relevant session and project functions. No files were modified.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent/apps/desktop/src
- grep listed exported functions from store/session.ts, limited to the first 40 matches
- Representative session exports include getRememberedSessionId, migrateSessionOwnerHintsForProfile, syncConfiguredDefaultProjectDir, applySessionTitle, and setMessagingListServer
- sed displayed store/projects.ts lines 290-360
- Displayed projects code includes gatewayRequest and projectProfile

## Concepts
- source inspection
- session store
- project store

## Files
- `store/session.ts`
- `store/projects.ts`

_Importance: 2 · Confidence: 1_
