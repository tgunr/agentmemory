---
type: file_edit
title: Updated PopClip INTEGRATION.md failure/feedback rules
description: Section 6.2 of popclip-hermes/INTEGRATION.md updated via patch
resource: agentmemory://observation/obs_mxubnwkg_88e6337ba37b
tags: ["PopClip extension API", "failure signaling via thrown Error", "non-disruptive feedback", "Idempotency-Key", "Retry-After", "HTTP 429/503 retries", "axios timeout and AbortController", "Markdown documentation update", "file_edit"]
timestamp: 2026-12-19T11:16:43.552470+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 4
confidence: 1
---
# Summary

A patch updated the PopClip integration documentation by adding explicit failure-signaling rules before the existing non-disruptive feedback rule. It preserves retry, timeout, clipboard-preservation, and empty-input guidance, making PopClip error handling clearer and less disruptive.

## Facts
- Patch to /home/davec/.hermes/kanban/workspaces/t_1d79f8ff/popclip-hermes/INTEGRATION.md succeeded; lint was skipped because there is no linter for .md files.
- Section 6.2 now states at most one automatic retry, only for HTTP 429/503, honoring Retry-After and reusing the same Idempotency-Key.
- It says never retry a timeout on send/ask without the idempotency key; with the key a retry is safe.
- New item 3 defines PopClip failure signaling: complete normally on success, throw an Error on failure; PopClip catches the throw and shows the shaking X.
- A bare popclip.showText(...) is for detail; a thrown Error is the failure signal. A thrown message starting with Settings error: or not signed in makes PopClip open the extension settings UI; popclip.settingsRequiredError() and popclip.signInRequiredError() do this explicitly, used for 401/missing key, with plain throws for the rest.
- New item 4 says feedback is non-disruptive: only showSuccess(), showFailure(), or showText(...); never popclip.pasteText() an error.
- Preserved nearby rules: errors never lose the text because the original string is never cleared from the clipboard or PopClip buffer, and a silent-mode failure still shows an error; send timeout is 10–15 s and ask timeoutSeconds defaults to 120, aborting with axios timeout or AbortController rather than leaving the PopClip bar spinning; empty input is an error via showText(Nothing to send), not an empty request.

## Concepts
- PopClip extension API
- failure signaling via thrown Error
- non-disruptive feedback
- Idempotency-Key
- Retry-After
- HTTP 429/503 retries
- axios timeout and AbortController
- Markdown documentation update

## Files
- `/home/davec/.hermes/kanban/workspaces/t_1d79f8ff/popclip-hermes/INTEGRATION.md`

_Importance: 4 · Confidence: 1_
