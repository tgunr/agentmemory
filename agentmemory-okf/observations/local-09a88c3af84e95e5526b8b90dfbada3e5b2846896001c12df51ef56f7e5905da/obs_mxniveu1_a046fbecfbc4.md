---
type: CommandRun
title: Inspect Hermes Application Bundles
description: Checking bundle identifiers and file metadata for Hermes installations
resource: agentmemory://observation/obs_mxniveu1_a046fbecfbc4
tags: ["macOS App Bundle", "CFBundleIdentifier", "symlink", "PlistBuddy", "commandrun"]
timestamp: 2026-12-14T17:04:07.897978+00:00
source: agentmemory
session_id: local-09a88c3af84e95e5526b8b90dfbada3e5b2846896001c12df51ef56f7e5905da
importance: 3
confidence: 1
---
# Summary

The user ran a shell loop to identify and inspect two different Hermes application installations in the /Applications directory. This reveals two distinct versions/distributions of the Hermes app with different bundle identifiers and file ownership.

## Facts
- /Applications/Hermes.app is a symlink to /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- /Applications/Hermes.app bundle identifier is com.nousresearch.hermes
- /Applications/Hermes 2.app bundle identifier is com.cedricziel.hermesApp
- /Applications/Hermes 2.app is owned by root:wheel

## Concepts
- macOS App Bundle
- CFBundleIdentifier
- symlink
- PlistBuddy

## Files
- `/Applications/Hermes.app`
- `/Applications/Hermes 2.app`

_Importance: 3 · Confidence: 1_
