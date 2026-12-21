---
type: CommandRun
title: Check Hermes Agent version, git state, and app.asar
description: Verified Hermes CLI version, install dir, git divergence, and Electron app.asar presence
resource: agentmemory://observation/obs_mxlyozzo_31a4ca94b7a6
tags: ["Hermes Agent CLI", "git status divergence", "Electron app.asar", "developer environment inspection", "commandrun"]
timestamp: 2026-12-13T14:51:30.228389+00:00
source: agentmemory
session_id: 20261213_084704_10fa10
importance: 3
confidence: 1
---
# Summary

The agent inspected the local Hermes Agent installation with a single terminal command, capturing CLI version metadata, the git install directory's divergence from origin/main, and the size/timestamp of the Electron app bundle at /Applications/Hermes.app/Contents/Resources/app.asar. This establishes the environment baseline (heavily ahead/behind git state) before further work on or within the Hermes installation.

## Facts
- Hermes Agent v1.0.3 (2026.9.24), upstream 97b7187a, local 0d114645 (+27197 carried commits)
- Install directory: /Users/davec/.hermes/hermes-agent; install method: git
- Git branch main vs origin/main is ahead 27197 and behind 15
- /Applications/Hermes.app/Contents/Resources/app.asar exists, 188672 bytes, dated Dec 13 08:50
- Command exit code 0, duration ~2127ms, no errors

## Concepts
- Hermes Agent CLI
- git status divergence
- Electron app.asar
- developer environment inspection

## Files
- `/Applications/Hermes.app/Contents/Resources/app.asar`
- `/Users/davec/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
