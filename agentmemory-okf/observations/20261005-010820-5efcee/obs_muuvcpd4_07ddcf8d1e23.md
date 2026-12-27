---
type: CommandRun
title: Hermes macOS release bundle verification
description: Checked build artifacts, sizes, gitignore status, and binary presence
resource: agentmemory://observation/obs_muuvcpd4_07ddcf8d1e23
tags: ["macOS app bundle structure", "release build verification", "gitignore", "commandrun"]
timestamp: 2026-10-05T06:28:46.310118+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 6
confidence: 1
---
# Summary

Verified a mac-arm64 Hermes desktop release build. The bundle is 315M with expected framework and resource sizes, and the release directory is properly gitignored. However, the MacOS directory containing the executable binary is missing, indicating the app may not actually launch despite the bundle appearing otherwise complete.

## Facts
- Version file contains 40.10.2
- Hermes.app bundle size is 315M (Frameworks 258M, Resources 57M)
- apps/desktop/release/ is gitignored at .gitignore line 119
- Hermes.app/Contents/MacOS/ directory does not exist; app may not launch
- Inner contents: _CodeSignature 336K, Info.plist 8.0K, PkgInfo 4.0K

## Concepts
- macOS app bundle structure
- release build verification
- gitignore

## Files
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`
- `~/.hermes/hermes-agent/.gitignore`

_Importance: 6 · Confidence: 1_
