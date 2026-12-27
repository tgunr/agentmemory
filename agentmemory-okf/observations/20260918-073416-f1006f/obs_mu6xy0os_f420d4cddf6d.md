---
type: CommandRun
title: Listed OKF export files and inspected bash process file descriptors
description: Terminal command listing /tmp/okf-export-* and lsof for PID 25845
resource: agentmemory://observation/obs_mu6xy0os_f420d4cddf6d
tags: ["shell command inspection", "lsof file descriptors", "OKF export", "commandrun"]
timestamp: 2026-09-18T12:34:51.769918+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

A shell command listed OKF export JSON files in /tmp, revealing a 142MB merged export file and an empty page file, then inspected open file descriptors for bash process 25845, which had mirror-okf.sh open for reading. This appears to be part of an OKF data export workflow using a mirror script on an external volume.

## Facts
- /tmp/okf-export-merged-XXXXXX.json is 142,643,218 bytes, owned by davec:wheel, created Sep 18 05:52
- /tmp/okf-export-page-XXXXXX.json is 0 bytes, owned by davec:wheel, created Sep 18 05:51
- lsof on bash PID 25845 shows open fd 255r pointing to /Volumes/ai/agentmemory-hooks/mirror-okf.sh
- Command exited with code 0 and produced no stderr

## Concepts
- shell command inspection
- lsof file descriptors
- OKF export

## Files
- `/tmp/okf-export-merged-XXXXXX.json`
- `/tmp/okf-export-page-XXXXXX.json`
- `/Volumes/ai/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_
