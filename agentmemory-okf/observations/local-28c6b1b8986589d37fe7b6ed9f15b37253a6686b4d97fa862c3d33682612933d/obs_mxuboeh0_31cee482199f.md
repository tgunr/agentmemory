---
type: file_edit
title: Renumbered and clarified PopClip error-handling rules in INTEGRATION.md
description: Patch to popclip-hermes/INTEGRATION.md corrected duplicate item numbers and finalized guidelines.
resource: agentmemory://observation/obs_mxuboeh0_31cee482199f
tags: ["PopClip extension", "error handling", "timeout and abort handling", "axios timeout", "AbortController", "documentation update", "secret hygiene", "file_edit"]
timestamp: 2026-12-19T11:17:06.756955+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 5
confidence: 1
---
# Summary

A documentation patch was applied to the PopClip Hermes integration notes, fixing a duplicated numbered list entry and completing the error-handling guideline list. This keeps the extension's failure contract, timeout behavior, and secret-hygiene rules consistent and actionable for implementers.

## Facts
- Patch modified /home/davec/.hermes/kanban/workspaces/t_1d79f8ff/popclip-hermes/INTEGRATION.md around lines 244-253.
- Fixed duplicate numbering: the old list had two item 4 entries; subsequent items were renumbered to 5, 6, 7, and 8.
- Item 4 retained: feedback is non-disruptive via showSuccess()/showFailure()/showText(...) only; never popclip.pasteText() an error.
- Item 5 retained: errors never lose text; the original string stays in the clipboard/PopClip buffer, and silent-mode failures still show an error.
- Item 6 retained: timeouts are 10-15 s for send and ask timeoutSeconds default 120; abort via axios timeout or AbortController instead of leaving the PopClip bar spinning.
- Item 7 retained: empty input is an error showing showText("Nothing to send"), not an empty request.
- Item 8 retained: never interpolate the API key, Authorization header, or full request body into a shown string.

## Concepts
- PopClip extension
- error handling
- timeout and abort handling
- axios timeout
- AbortController
- documentation update
- secret hygiene

## Files
- `/home/davec/.hermes/kanban/workspaces/t_1d79f8ff/popclip-hermes/INTEGRATION.md`

_Importance: 5 · Confidence: 1_
