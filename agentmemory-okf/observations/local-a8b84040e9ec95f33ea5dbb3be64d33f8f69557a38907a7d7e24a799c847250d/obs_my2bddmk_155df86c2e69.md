---
type: CommandRun
title: List junk emails via himalaya CLI
description: Terminal command checking iCloud and Gmail Junk folders
resource: agentmemory://observation/obs_my2bddmk_155df86c2e69
tags: ["himalaya CLI", "email CLI", "junk mail", "IMAP", "commandrun"]
timestamp: 2026-12-25T01:30:41.852632+00:00
source: agentmemory
session_id: local-a8b84040e9ec95f33ea5dbb3be64d33f8f69557a38907a7d7e24a799c847250d
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to list recent junk emails from both iCloud (default) and Gmail accounts using the himalaya CLI. iCloud returned 8 junk messages with subjects ranging from Paramount+ to History Facts, while Gmail's Junk folder was empty. The command completed successfully with exit code 0.

## Facts
- Tool: terminal, command: himalaya envelope list for accounts default (iCloud) and gmail, folder Junk, limit 8
- iCloud Junk returned 8 emails (IDs 267829–267836), Gmail Junk returned empty
- Exit code: 0, duration: 1432 ms, status: ok, no error
- Command ran from /tmp directory

## Concepts
- himalaya CLI
- email CLI
- junk mail
- IMAP

## Files
- `/tmp`

_Importance: 2 · Confidence: 1_
