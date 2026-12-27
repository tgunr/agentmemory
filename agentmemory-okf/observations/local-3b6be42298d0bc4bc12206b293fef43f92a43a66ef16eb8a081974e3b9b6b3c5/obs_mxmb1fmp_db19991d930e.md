---
type: Search
title: Explored macOS signing identity logic in Hermes CLI desktop module
description: Searched for _desktop_macos_local_signing_identity usage in hermes_cli/main_desktop.py
resource: agentmemory://observation/obs_mxmb1fmp_db19991d930e
tags: ["macOS code signing", "codesign", "hermes_cli desktop build", "search"]
timestamp: 2026-12-13T20:37:05.761036+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 2
confidence: 1
---
# Summary

The agent searched for the _desktop_macos_local_signing_identity function to understand macOS code signing configuration in the Hermes CLI desktop build pipeline. The search revealed both the function implementation using subprocess codesign -dv and its usage at line 862 where the signing identity is configured for bundle re-signing.

## Facts
- Command searched hermes_cli/main_desktop.py for _desktop_macos_local_signing_identity with 40 lines of context
- Found function around lines 654-660 that runs codesign -dv on app bundle and returns None on exception
- Found usage at line 862 where configured identity defaults to "-" if not set
- Line 864 comment indicates new signature replaces existing live release bundle
- Command completed successfully with exit code 0

## Concepts
- macOS code signing
- codesign
- hermes_cli desktop build

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main_desktop.py`

_Importance: 2 · Confidence: 1_
