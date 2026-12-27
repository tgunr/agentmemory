---
type: CommandRun
title: zsh autojump bisect reveals parse error and checksum mismatch
description: bisect.sh testing j function availability across shell modes
resource: agentmemory://observation/obs_muuuvple_d9688768a536
tags: ["zsh", "autojump", "shell bisect", "parse error", "md5 checksum", "commandrun"]
timestamp: 2026-10-05T06:15:33.454161+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 5
confidence: 1
---
# Summary

A bisect script was run to diagnose why the j (autojump) function fails in certain zsh contexts. Direct sourcing works in a clean shell but fails in login shells with a parse error at line 85 near `()'. The file's on-disk md5 differs from what zsh reads, suggesting on-the-fly modification or a viewing discrepancy between shell and disk.

## Facts
- Case A (interactive, no rc files, direct source): typeset j succeeds (A_OK)
- Case B (interactive, full rc non-login): autojump.zsh:85 parse error near `()', but SHELLUP works
- Case C (real interactive login shell): parse error persists at autojump.zsh:85; after direct source, j is "n" (not a function)
- SSH tunnel already running at PID 19834 during Case C
- Case D: on-disk md5 f5a7640bd1ddf27dbd6e8ddf7403d06b differs from read md5 91b6e216d7dda484fb0f8d559fb6ba60; as-read.txt saved

## Concepts
- zsh
- autojump
- shell bisect
- parse error
- md5 checksum

## Files
- `/tmp/hermes-verify-aj/bisect.sh`
- `/Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh`
- `/tmp/hermes-verify-aj/as-read.txt`

_Importance: 5 · Confidence: 1_
