---
type: FileRead
title: Read macOS code signing functions from main_desktop.py
description: File read at offset 600, limit 120, 54ms duration
resource: agentmemory://observation/obs_mxm9qlno_0b74d3a49d84
tags: ["macOS code signing", "CFBundleIdentifier", "codesign --verify --deep --strict", "Hermes CLI desktop module", "fileread"]
timestamp: 2026-12-13T20:00:40.740378+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

Read a segment of main_desktop.py containing macOS desktop code signing helper functions. These functions handle bundle identifier extraction from Info.plist, signing identity resolution from config, codesign verification, and signature metadata parsing for .app bundles. Important for understanding how Hermes signs macOS desktop applications.

## Facts
- Read file /Users/davec/.hermes/hermes-agent/hermes_cli/main_desktop.py
- Function _desktop_macos_bundle_id extracts CFBundleIdentifier from Info.plist, handling .framework bundles
- Function _desktop_macos_local_signing_identity reads desktop.macos_signing_identity config, falls back to ad-hoc signing
- Function _codesign_verify runs codesign --verify --deep --strict on an app bundle
- Function _macos_signature_summary parses codesign -dv output for TeamIdentifier and verification status
- Tool output truncated after line ~672

## Concepts
- macOS code signing
- CFBundleIdentifier
- codesign --verify --deep --strict
- Hermes CLI desktop module

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main_desktop.py`

_Importance: 3 · Confidence: 1_
