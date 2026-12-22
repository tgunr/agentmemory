---
type: Error
title: Broken symlink for restore-hermes-desktop script
description: Terminal command failed with exit code 1
resource: agentmemory://observation/obs_mxm3zzlc_6d5aec1ef270
tags: ["broken symlink", "terminal command execution", "Hermes desktop restore script", "error"]
timestamp: 2026-12-13T17:20:01.008149+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 4
confidence: 1
---
# Summary

A terminal command to inspect the restore-hermes-desktop entrypoint failed because the symlink exists but its target script is missing. The ls succeeded showing the link, but head could not read the file, indicating a broken symlink that prevents the Hermes desktop restore workflow.

## Facts
- Command executed: ls -l ~/.hermes/bin/restore-hermes-desktop; head -20 ~/.hermes/bin/restore-hermes-desktop
- Exit code: 1, status: error, is_error: true
- Symlink exists at /Users/davec/.hermes/bin/restore-hermes-desktop pointing to /Users/davec/.hermes/skills/software-development/hermes-desktop/scripts/restore-local-build.sh
- head reports "No such file or directory", confirming the symlink target is missing

## Concepts
- broken symlink
- terminal command execution
- Hermes desktop restore script

## Files
- `/Users/davec/.hermes/bin/restore-hermes-desktop`
- `/Users/davec/.hermes/skills/software-development/hermes-desktop/scripts/restore-local-build.sh`

_Importance: 4 · Confidence: 1_
