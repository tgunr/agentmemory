---
type: CommandRun
title: stat command fails due to BSD vs GNU stat incompatibility
description: Attempted to check /tmp/llamacpp.tar.gz size and modification time
resource: agentmemory://observation/obs_mtg4kioh_0fe5e115773e
tags: ["BSD stat", "GNU stat", "macOS command-line utilities", "file metadata inspection", "commandrun"]
timestamp: 2026-08-30T18:10:32.461467+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 3
confidence: 1
---
# Summary

A terminal command tried to inspect /tmp/llamacpp.tar.gz using GNU stat's -c formatting option, but the host runs BSD/macOS stat, which rejects -c as an illegal option. The failure prevented the file size and modification time check from completing, highlighting a portability issue between GNU and BSD stat implementations.

## Facts
- Command used GNU stat syntax: stat -c '%s bytes, modified %y' /tmp/llamacpp.tar.gz
- Error: stat: illegal option -- c; system uses BSD/macOS stat which does not support -c
- BSD stat uses -f format flag instead of GNU's -c
- Command included sleep 5 between two stat invocations to compare file state before/after
- Exit code reported as 0 despite the stat utility failing

## Concepts
- BSD stat
- GNU stat
- macOS command-line utilities
- file metadata inspection

## Files
- `/tmp/llamacpp.tar.gz`

_Importance: 3 · Confidence: 1_
