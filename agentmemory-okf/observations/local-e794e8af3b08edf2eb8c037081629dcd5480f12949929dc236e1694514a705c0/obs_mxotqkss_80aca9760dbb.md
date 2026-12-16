---
type: FileRead
title: Read OpenWarp Handoff Document
description: Reviewing build and launch verification notes
resource: agentmemory://observation/obs_mxotqkss_80aca9760dbb
tags: ["ad-hoc signing", "macOS keychain ACL", "CLI smoke test", "OSS channel", "build verification", "fileread"]
timestamp: 2026-12-15T14:56:04.300529+00:00
source: agentmemory
session_id: local-e794e8af3b08edf2eb8c037081629dcd5480f12949929dc236e1694514a705c0
importance: 4
confidence: 1
---
# Summary

The agent read the HANDOFF.md file to understand the current state of the OpenWarp build. The document provides a comprehensive verification of the latest build, launch, and CLI smoke tests, while noting a specific friction point with macOS keychain prompts during ad-hoc signing.

## Facts
- Project: OpenWarp (OSS channel, bundle ID: dev.warp.WarpOss)
- Build status: Verified successful (exit 0) via ./script/run
- Artifacts produced: WarpOss.app and WarpOss.dmg
- Known issue: Rebuilds trigger macOS keychain ACL prompts due to ad-hoc signing changing cdhash
- CLI smoke tests passed for --help, --version, completions, and schema dumping
- No application source changes were made in this task; only skills-lock.json was modified previously

## Concepts
- ad-hoc signing
- macOS keychain ACL
- CLI smoke test
- OSS channel
- build verification

## Files
- `/Users/davec/.hermes/kanban/attachments/t_86c71b3d/HANDOFF.md`

_Importance: 4 · Confidence: 1_
