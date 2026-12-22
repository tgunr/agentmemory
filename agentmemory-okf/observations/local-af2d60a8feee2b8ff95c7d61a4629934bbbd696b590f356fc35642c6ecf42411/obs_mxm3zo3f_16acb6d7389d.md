---
type: CommandRun
title: Terminal inspected Hermes git state and app installation
description: Ran git log, git describe, hermes --version, pgrep, and ls against /Applications/Hermes.app
resource: agentmemory://observation/obs_mxm3zo3f_16acb6d7389d
tags: ["Hermes Agent version check", "git describe", "macOS app bundle symlink", "local development environment inspection", "commandrun"]
timestamp: 2026-12-13T17:19:46.107782+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to verify the local Hermes Agent installation, including recent commit history, version tags, running processes, and the macOS app bundle symlink. The output confirms Hermes v1.0.3+14 is installed via git under /Users/davec/.hermes/hermes-agent with /Applications/Hermes.app pointing to the mac-arm64 release build.

## Facts
- Git HEAD is 2b1fbf2992 "chore: land stashed lint and desktop i18n index fixes"; previous commits 7ed2412ed1 and 284a885cfd
- git describe --tags returned canary.20261212T203744Z-v1.0.3-14-g2b1fbf2992
- Hermes Agent v1.0.3+14.g2b1fbf2 (2026.9.24) · upstream 97b7187a · local 2b1fbf29 (+27211 carried commits)
- Install directory: /Users/davec/.hermes/hermes-agent; install method: git
- /Applications/Hermes.app is a symlink -> /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- Command exit code 0, duration 2935ms, no error

## Concepts
- Hermes Agent version check
- git describe
- macOS app bundle symlink
- local development environment inspection

## Files
- `/Applications/Hermes.app`
- `/Users/davec/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
