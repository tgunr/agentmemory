---
type: CommandRun
title: Failed to read Hermes LevelDB log file
description: Attempted strings/grep on 018831.log in Hermes Local Storage
resource: agentmemory://observation/obs_mtye0ku6_6b49b219d023
tags: ["Hermes desktop app", "LevelDB local storage", "log file inspection", "commandrun"]
timestamp: 2026-09-12T12:54:49.466330+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

The agent attempted to inspect Hermes desktop app's LevelDB logs by running strings and grep on log file 018831.log to find hermes.desktop. or botChat entries. The operation failed because the specified log file does not exist in the Local Storage leveldb directory, though the shell exited with code 0.

## Facts
- Command targeted ~/Library/Application Support/Hermes/Local Storage/leveldb/018831.log
- strings utility reported: can't open file: 018831.log (No such file or directory)
- Search patterns were hermes.desktop. and botChat with -A2 context lines
- Shell exit code was 0 despite the file open error

## Concepts
- Hermes desktop app
- LevelDB local storage
- log file inspection

## Files
- `~/Library/Application Support/Hermes/Local Storage/leveldb/018831.log`

_Importance: 2 · Confidence: 1_
