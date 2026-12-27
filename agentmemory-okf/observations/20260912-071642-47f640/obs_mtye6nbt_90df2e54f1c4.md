---
type: CommandRun
title: Hermes LevelDB session ID search returned empty
description: Searched LevelDB log and ldb files for hermes.desktop.lastSessionId.profile patterns
resource: agentmemory://observation/obs_mtye6nbt_90df2e54f1c4
tags: ["LevelDB", "Hermes desktop session ID", "local storage", "commandrun"]
timestamp: 2026-09-12T12:59:32.619786+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

A terminal grep command searched Hermes desktop LevelDB storage files for last session ID profile patterns across *.log and *.ldb files, but returned no matches. The empty result suggests either the profile data is stored differently, the files don't contain the expected pattern, or the session data hasn't been written yet.

## Facts
- Command searched ~/Library/Application Support/Hermes/"Local Storage"/leveldb directory
- Grep pattern targeted hermes.desktop.lastSessionId.profile.[a-z]*.{0,80} in *.log and *.ldb files
- Output was empty — no matching session profile data found
- Exit code 0, no errors reported

## Concepts
- LevelDB
- Hermes desktop session ID
- local storage

## Files
- `~/Library/Application Support/Hermes/"Local Storage"/leveldb`

_Importance: 3 · Confidence: 1_
