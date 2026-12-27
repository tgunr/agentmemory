---
type: CommandRun
title: Hermes macOS app process and signature verification
description: Terminal check of running Hermes processes, code signature, and desktop.log boot output
resource: agentmemory://observation/obs_mxmb4n9d_d6b1a1460f9f
tags: ["macOS code signing (codesign)", "Electron helper processes", "Hermes desktop application boot sequence", "commandrun"]
timestamp: 2026-12-13T20:39:35.617884+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A terminal command verified the Hermes desktop application on macOS by listing running processes, checking the code signature of /Applications/Hermes.app, and tailing ~/.hermes/logs/desktop.log. The app is running from the user's .hermes agent directory with bundle ID com.nousresearch.hermes and team ID BG856GB4D8; signature verification passed and the boot log shows a healthy startup with gateway and renderer connections established.

## Facts
- Three Hermes processes running: main app (PID 74409), GPU helper (PID 74434), network service helper (PID 74435)
- App binary path: /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes
- Code signature: Identifier=com.nousresearch.hermes, TeamIdentifier=BG856GB4D8, deep strict verification passed (VERIFY OK)
- desktop.log shows Hermes gateway ready, backend.ready in 5676ms, renderer gateway connected, local/default profile active
- Command completed successfully in 713ms with no errors

## Concepts
- macOS code signing (codesign)
- Electron helper processes
- Hermes desktop application boot sequence

## Files
- `/Applications/Hermes.app`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`
- `~/.hermes/logs/desktop.log`

_Importance: 5 · Confidence: 1_
