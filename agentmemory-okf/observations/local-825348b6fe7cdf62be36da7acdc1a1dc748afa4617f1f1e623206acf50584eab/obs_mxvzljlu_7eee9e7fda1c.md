---
type: CommandRun
title: Freefall app installation and git branch check
description: Terminal command verifying Freefall.app presence and repo status
resource: agentmemory://observation/obs_mxvzljlu_7eee9e7fda1c
tags: ["macOS application bundle", "Application Support directory", "git branch", "commandrun"]
timestamp: 2026-12-20T15:14:30.402180+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command located Freefall.app installations, inspected the Application Support directory contents, and checked the git branch in the user's Freefall workspace. The app is installed at /Applications/Freefall.app, support data exists under ~/Library/Application Support/Freefall, and the git repo is clean on branch main.

## Facts
- Tool: terminal, exit code 0, status ok, no error
- /Applications/Freefall.app exists
- ~/Library/Application Support/Freefall contains history.json, models/, readiness.json
- Git repository at /Users/davec/Work/freefall is on branch main
- Git status --short showed no pending changes

## Concepts
- macOS application bundle
- Application Support directory
- git branch

## Files
- `/Applications/Freefall.app`
- `~/Library/Application Support/Freefall`
- `/Users/davec/Work/freefall`

_Importance: 5 · Confidence: 1_
