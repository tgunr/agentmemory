---
type: CommandRun
title: Search for tq_switch.sh and tq_stop.sh scripts
description: find command under /Users/davec
resource: agentmemory://observation/obs_mta86qlb_68a84ef30ff0
tags: ["file search", "tq scripts", "AppleScript automation", "commandrun"]
timestamp: 2026-08-26T15:05:10.937791+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 3
confidence: 1
---
# Summary

A find search under /Users/davec did not locate any tq_switch.sh or tq_stop.sh scripts. It did surface several related tq_ files: tq_install.sh, tq_install.log, and three AppleScript files (tq_diag, tq_run, tq_run2). This suggests the switch/stop scripts may not exist yet or are stored elsewhere.

## Facts
- Command searched for files matching tq*swith*.sh and tq*stop*.sh up to depth 3, plus tq* files up to depth 2
- No tq_switch.sh or tq_stop.sh files found
- Found related files in /Users/davec: tq_diag.applescript, tq_install.log, tq_run.applescript, tq_run2.applescript, tq_install.sh
- Exit code 0 (no error)

## Concepts
- file search
- tq scripts
- AppleScript automation

## Files
- `/Users/davec/tq_install.sh`
- `/Users/davec/tq_install.log`
- `/Users/davec/tq_diag.applescript`
- `/Users/davec/tq_run.applescript`
- `/Users/davec/tq_run2.applescript`

_Importance: 3 · Confidence: 1_
