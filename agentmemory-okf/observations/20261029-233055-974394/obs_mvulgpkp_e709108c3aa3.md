---
type: CommandRun
title: Hostname check and Hermes.app symlink verification
description: Local machine identity and SSH reachability to pro.local
resource: agentmemory://observation/obs_mvulgpkp_e709108c3aa3
tags: ["hostname", "SSH connectivity", "macOS symlink", "アプリケーションバンドル", "commandrun"]
timestamp: 2026-10-30T06:31:39.381762+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 3
confidence: 1
---
# Summary

Ran a composite terminal command to confirm local machine identity (Mini.local / Mini), verify SSH connectivity to pro.local, and inspect the Hermes.app installation. Hermes.app is not a standalone app bundle but a symlink into the hermes-agent release directory for mac-arm64.

## Facts
- Local hostname: Mini.local, LocalHostName: Mini
- SSH to pro.local succeeds and returns hostname pro.local
- /Applications/Hermes.app is a symlink (75 bytes) pointing to /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- Symlink owned by davec:admin, created Jul 4 05:52

## Concepts
- hostname
- SSH connectivity
- macOS symlink
- アプリケーションバンドル

## Files
- `/Applications/Hermes.app`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`

_Importance: 3 · Confidence: 1_
