---
type: FileRead
title: Read user profile and preferences
description: Loading USER.md for user context
resource: agentmemory://observation/obs_mxno25pk_7dce9873f7c5
tags: ["umbrella naming", "mDNS ULA issues", "patch stack workflow", "Git rebase auto-stash", "fileread"]
timestamp: 2026-12-14T19:29:20.744331+00:00
source: agentmemory
session_id: local-b703780fc520eb26fb439fbc4f4a63ad4af592788ff381a6c600937dce6e382b
importance: 7
confidence: 1
---
# Summary

The agent retrieved the user's personal configuration and preference file. This contains critical information regarding naming conventions, network architecture, and specific Git workflows to ensure future tool usage and code contributions align with the user's established patterns.

## Facts
- User prefers class-level/umbrella naming conventions for new skills (e.g., `projects` vs `cnc-projects`).
- Infrastructure: macOS, Hermes multi-gateway (viewer on mini.local, SSH via pro.local 192.168.88.128).
- PVE access: 10.1.2.1 via root only; pro.local mDNS issues require literal IPv4.
- Work context: Abacus (/Volumes/AI/Abacus, abacus.ai).
- Git workflow: Local main tracks upstream HEAD + personal commits; uses `branch.main.rebase=true` and `rebase.autoStash=true`.
- Git repo: ~/.hermes/hermes-agent uses a patch stack; `tg` (tgunr) for topic-branch fixes.

## Concepts
- umbrella naming
- mDNS ULA issues
- patch stack workflow
- Git rebase auto-stash

## Files
- `/Users/davec/.hermes/profiles/free/memories/USER.md`

_Importance: 7 · Confidence: 1_
