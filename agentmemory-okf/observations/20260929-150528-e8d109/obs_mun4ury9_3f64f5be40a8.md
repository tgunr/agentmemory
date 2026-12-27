---
type: CommandRun
title: Read en.ts i18n project/status/remote override strings
description: Terminal sed command displayed lines 3189-3210 of the desktop English locale file
resource: agentmemory://observation/obs_mun4ury9_3f64f5be40a8
tags: ["i18n localization", "TypeScript object literals", "pluralization", "remote host override", "commandrun"]
timestamp: 2026-09-29T20:32:36.605296+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 2
confidence: 1
---
# Summary

The terminal command read a slice of the desktop app's English localization file and revealed UI strings for project switching, session status, and remote host overrides. This is relevant for understanding i18n patterns such as count-based pluralization and parameterized remote-connection messages.

## Facts
- Command: sed -n '3189,3210p' /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts; exit code 0 and no error.
- projectSwitcher defines title 'Project', allProjects 'All projects', and newProject 'New project…'.
- status defines unread, needsInput, and working as count-based functions returning singular or plural strings: unread uses '1 unread session' vs `${count} unread sessions`; needsInput uses '1 session needs your answer' vs `${count} sessions need your answer`; working uses '1 session running' vs `${count} sessions running`.
- remoteOverride defines menuItem 'Connect to a remote host…', badge mapping host to `Runs on ${host}`, title mapping profile to `Connect ${profile} to a remote host`, a description saying sessions in this profile will run on the remote Hermes it points at instead of this computer, urlLabel 'Remote address', urlPlaceholder 'https://hermes.example.com', and urlInvalid 'Enter a full address starting with http:// or https://'.

## Concepts
- i18n localization
- TypeScript object literals
- pluralization
- remote host override

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 2 · Confidence: 1_
