---
type: file_write
title: Create cleanup/verification shell script for imgtagplus-fork
description: Script at /tmp/hermes-verify-cleanup-npm.sh written to validate a clean npm install and test run
resource: agentmemory://observation/obs_mupt7217_bcd5edb5dd11
tags: ["shell script verification", "npm install and npm test", "git clean/status check", "file_write"]
timestamp: 2026-10-01T17:29:32.674815+00:00
source: agentmemory
session_id: 20261001_122432_0d184a
importance: 3
confidence: 1
---
# Summary

A verification helper script was created to reproduce a clean install/test cycle in the imgtagplus-fork repository. It first wipes logs and restores tracked files, then reports git status, installs dependencies, and runs the test suite while capturing the exit code. This supports diagnosing failures that only appear on a clean tree.

## Facts
- Script path: /tmp/hermes-verify-cleanup-npm.sh (resolved to /private/tmp/hermes-verify-cleanup-npm.sh), 323 bytes, verified written
- Script cd's into /Users/davec/Desktop/DXF/imgtagplus-fork before running
- Removes stale imgtagplus_*.log files and restores .DS_Store via git checkout -- .DS_Store (errors suppressed)
- Runs git status --short, then npm install --no-audit --no-fund (output tail -3), then npm test (output tail -3)
- Prints npm_test_exit=$? to capture the test exit status
- Linter not applicable/skipped for .sh files

## Concepts
- shell script verification
- npm install and npm test
- git clean/status check

## Files
- `/tmp/hermes-verify-cleanup-npm.sh`

_Importance: 3 · Confidence: 1_
