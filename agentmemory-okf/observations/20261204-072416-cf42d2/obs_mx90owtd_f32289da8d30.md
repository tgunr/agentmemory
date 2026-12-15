---
type: CommandRun
title: Run remote test script via SCP and SSH
description: Executing test_panels.py on remote server
resource: agentmemory://observation/obs_mx90owtd_f32289da8d30
tags: ["remote execution", "integration testing", "plistlib parsing", "error handling", "commandrun"]
timestamp: 2026-12-04T13:26:25.057330+00:00
source: agentmemory
session_id: 20261204_072416_cf42d2
importance: 5
confidence: 1
---
# Summary

The user executed a remote test script via SSH to validate panel rendering logic. The tests identified specific failure cases including missing source directories and malformed plist files, which are part of the intended test coverage.

## Facts
- Command used scp to transfer /Users/davec/.hermes/cache/scratch/test_panels.py to 10.1.2.1:/tmp/test_panels.py
- Test script encountered a RuntimeError: Source unavailable: /tmp/panel-scan-test-zbqyewmz/source
- Test script encountered a plistlib.InvalidFileException: Invalid file during exclusion check
- Test suite summary indicates coverage for: inclusion/exclusion/unexclusion, incremental, changed render, missing source, lock, malformed tag, no download

## Concepts
- remote execution
- integration testing
- plistlib parsing
- error handling

## Files
- `/Users/davec/.hermes/cache/scratch/test_panels.py`
- `/tmp/test_panels.py`

_Importance: 5 · Confidence: 1_
