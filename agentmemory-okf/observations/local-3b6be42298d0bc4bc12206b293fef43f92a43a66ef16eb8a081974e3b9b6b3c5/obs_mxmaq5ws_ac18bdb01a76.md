---
type: CommandRun
title: Verify Hermes desktop app resources exist
description: Terminal command checked app.asar and Resources directory after 60-second sleep
resource: agentmemory://observation/obs_mxmaq5ws_ac18bdb01a76
tags: ["Electron app.asar", "macOS application bundle", "desktop app resources", "commandrun"]
timestamp: 2026-12-13T20:28:19.948400+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

A terminal command slept for 60 seconds then listed the Hermes desktop app's Resources directory to confirm app.asar exists. The file is present at 188,952 bytes alongside localization folders and Assets.car, indicating the desktop application bundle is intact.

## Facts
- Command ran for 60483 ms (60s sleep + directory listing)
- app.asar exists at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar, size 188952 bytes
- Resources directory contains app.asar, app.asar.unpacked, Assets.car, and multiple .lproj localization folders
- Exit code 0, no error

## Concepts
- Electron app.asar
- macOS application bundle
- desktop app resources

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`

_Importance: 3 · Confidence: 1_
