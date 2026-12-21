---
type: CommandRun
title: Surveyed agentmemory summary directory for permalink frontmatter and git tracking
description: ~/.startup/basic-memory/summary/agentmemory
resource: agentmemory://observation/obs_mtg0qi7g_d052fa6fc001
tags: ["frontmatter permalink", "git ls-files", "markdown file inventory", "commandrun"]
timestamp: 2026-08-30T16:23:13.320879+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 4
confidence: 1
---
# Summary

Ran a terminal survey of the agentmemory summary directory to distinguish pre-existing files (with permalink frontmatter) from new ones (without). Found 61 files with permalink and none without, all with today's mtime, and confirmed none are git-tracked. This establishes the directory's current state before any memory-writing operations.

## Facts
- 61 markdown files have a top-level permalink field; 0 markdown files lack one
- Oldest file mtimes are all from 2026-08-30 11:21, matching event files like evt_f74e4c828001lE8c3HJkR2LRBT.md
- Git repository at ~/.startup/basic-memory tracks 0 files under summary/agentmemory/
- Command exit code was 0

## Concepts
- frontmatter permalink
- git ls-files
- markdown file inventory

## Files
- `~/.startup/basic-memory/summary/agentmemory`

_Importance: 4 · Confidence: 1_
