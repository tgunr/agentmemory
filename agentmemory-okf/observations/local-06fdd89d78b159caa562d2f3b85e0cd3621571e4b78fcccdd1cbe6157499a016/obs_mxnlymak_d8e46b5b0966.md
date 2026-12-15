---
type: CommandRun
title: Inspect Hermes desktop process and logs
description: Checking running processes, app assets, and recent log entries
resource: agentmemory://observation/obs_mxnlymak_d8e46b5b0966
tags: ["Chromium browser requirement", "SSH gateway", "app.asar", "Hermes Agent", "commandrun"]
timestamp: 2026-12-14T18:30:36.380345+00:00
source: agentmemory
session_id: local-06fdd89d78b159caa562d2f3b85e0cd3621571e4b78fcccdd1cbe6157499a016
importance: 3
confidence: 1
---
# Summary

The user executed a command to check for running Hermes processes, verify the existence of the app's asar file, and tail the desktop logs. The logs reveal a configuration error regarding Chromium browser requirements for real-profile browsing and show successful SSH gateway attachments.

## Facts
- Running Hermes Agent v1.0.3 (2026.9.24) stable
- Appasar file found at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar
- Error logged: 'browser.use_real_profile is on, but your default browser is not a supported Chromium browser'
- SSH control masters established for local/remote connections

## Concepts
- Chromium browser requirement
- SSH gateway
- app.asar
- Hermes Agent

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `/Users/davec/.hermes/logs/desktop.log`

_Importance: 3 · Confidence: 1_
