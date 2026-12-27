---
type: CommandRun
title: Extracted _desktop_macos_local_codesign signing function from hermes_cli
description: grep -n '_desktop_macos_local_codesign' -A 60 hermes_cli/main_desktop.py | sed -n 1,75p
resource: agentmemory://observation/obs_mxmb1295_aa184f9d51a9
tags: ["macOS code signing", "codesign entitlements", "ad-hoc signature designated requirement", "TCC permissions persistence", "hardened runtime", "commandrun"]
timestamp: 2026-12-13T20:36:48.425298+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A terminal grep extracted the _desktop_macos_local_codesign function from hermes_cli/main_desktop.py, revealing how the Hermes desktop agent signs local macOS app builds. The function performs inside-out code signing: standalone Mach-O binaries first, then nested frameworks and helper apps, using entitlement plists and ad-hoc designated requirements to stabilize TCC permissions across rebuilds. Missing entitlement plists cause a hard failure so callers fall back to legacy signing.

## Facts
- Command executed: grep for _desktop_macos_local_codesign in /Users/davec/.hermes/hermes-agent/hermes_cli/main_desktop.py starting at line 728
- Function _desktop_macos_local_codesign signs a local macOS build inside-out with repo entitlements and identifier-pinned designated requirement for ad-hoc signatures
- Requires entitlements.mac.plist and entitlements.mac.inherit.plist under desktop_dir/electron; raises FileNotFoundError if missing
- Uses codesign --force --sign identity --timestamp=none with --options runtime for hardened runtime
- Ad-hoc signatures (identity '-') use --requirements '=designated => identifier "..."' so TCC persists across rebuilds
- Signing order: standalone Mach-O files (.node, .dylib, chrome_crashpad_handler, spawn-helper) first with runtime=False, then nested frameworks/helper apps deepest first
- Raises on signing failure; returns True after strict verification; returns False if codesign not found
- Tool output was truncated after line ~780+; full function extends beyond visible output

## Concepts
- macOS code signing
- codesign entitlements
- ad-hoc signature designated requirement
- TCC permissions persistence
- hardened runtime

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main_desktop.py`

_Importance: 5 · Confidence: 1_
