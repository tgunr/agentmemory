---
type: CommandRun
title: Verified Hermes CDP endpoint on port 9333
description: Diagnostic check that port 9333 is listening and CDP /json/version and /json targets respond
resource: agentmemory://observation/obs_mtd8twap_db3974db8823
tags: ["Chrome DevTools Protocol (CDP)", "port listening check", "Hermes app debugging", "commandrun"]
timestamp: 2026-08-28T17:46:29.949635+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

Ran a sleep-and-check command to confirm port 9333 is accepting connections and that the Chrome DevTools Protocol endpoints respond. The Hermes desktop app is running and exposing CDP with one active page target, useful for debugging or automation against the app.

## Facts
- Port 9333 is LISTENing on localhost, process Hermes PID 72281 user davec
- CDP /json/version returns Browser Chrome/144.0.7559.236, Protocol-Version 1.3, Hermes/0.17.0, Electron/40.10.2
- CDP /json targets lists one page target id 0B16CFA5159F1DB1E02A45DB8F30E8BC with file:// URL under /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- Command exit code 0, no errors

## Concepts
- Chrome DevTools Protocol (CDP)
- port listening check
- Hermes app debugging

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/index.html`

_Importance: 4 · Confidence: 1_
