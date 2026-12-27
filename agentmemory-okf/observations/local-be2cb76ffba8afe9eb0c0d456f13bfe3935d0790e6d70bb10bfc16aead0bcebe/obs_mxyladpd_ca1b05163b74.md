---
type: CommandRun
title: Replaced local projects dir with symlink to /Volumes/projects
description: Moved ~/projects to backup, linked /Volumes/projects, verified read/write access
resource: agentmemory://observation/obs_mxyladpd_ca1b05163b74
tags: ["symbolic link", "directory migration", "project directory setup", "commandrun"]
timestamp: 2026-12-22T10:57:13.441956+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

A terminal command replaced the local ~/projects directory with a symlink to /Volumes/projects. The original directory was backed up with a timestamp, the symlink was created, and both read access (listing Develop contents) and write access (touch test) were verified successfully. The operation was flagged for deletion in a root path but auto-approved.

## Facts
- Command ran at /home/davec, duration 2101ms, exit code 0, no error
- Original ~/projects renamed to projects.emptydir-bak-<timestamp>
- Created symlink projects -> /Volumes/projects
- readlink -f /Users/davec/projects resolves to /home/projects
- /Users/davec/projects/Develop contains: CameraGrid, Factor, Leveler, TiltPal, V, voice-translate, VoidBreath
- Write probe touch /Users/davec/projects/Develop/.hermes_wtest succeeded (write OK)
- Command was flagged (delete in root path) and auto-approved by smart approval

## Concepts
- symbolic link
- directory migration
- project directory setup

## Files
- `/home/davec/projects`
- `/Volumes/projects`
- `/home/projects`
- `/Users/davec/projects/Develop`

_Importance: 5 · Confidence: 1_
