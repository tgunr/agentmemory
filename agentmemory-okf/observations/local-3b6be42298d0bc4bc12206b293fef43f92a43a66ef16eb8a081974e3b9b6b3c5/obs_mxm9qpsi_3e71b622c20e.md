---
type: FileRead
title: Read macOS desktop re-signing logic in main_desktop.py
description: Lines 810-868 showing _desktop_macos_relaunchable_fixup function
resource: agentmemory://observation/obs_mxm9qpsi_3e71b622c20e
tags: ["macOS code signing", "TCC grants", "Hermes desktop app self-update", "ad-hoc signing", "codesign", "fileread"]
timestamp: 2026-12-13T20:00:46.098705+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

The agent read a section of main_desktop.py containing the _desktop_macos_relaunchable_fixup function, which manages macOS code signing for Hermes desktop self-updates to prevent TCC grant loss. The function implements fallback signing policies between publisher-signed installs, configured local identities, and ad-hoc signing, while never raising exceptions.

## Facts
- Successfully read file /Users/davec/.hermes/hermes-agent/hermes_cli/main_desktop.py via read_file tool (status: ok, 37ms)
- Content shows _desktop_macos_relaunchable_fixup function starting at line 823, which re-signs locally-built macOS apps to preserve TCC grants during self-update
- Function checks publisher_signing_configured via CSC_LINK or APPLE_SIGNING_IDENTITY environment variables
- Clears quarantine xattrs with xattr -cr before signing, handles fallback between configured identity, identifier-pinned ad-hoc, and legacy cdhash-only sign
- Function is a No-op with publisher identity or intact Developer ID signature, and never raises exceptions

## Concepts
- macOS code signing
- TCC grants
- Hermes desktop app self-update
- ad-hoc signing
- codesign

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main_desktop.py`

_Importance: 4 · Confidence: 1_
