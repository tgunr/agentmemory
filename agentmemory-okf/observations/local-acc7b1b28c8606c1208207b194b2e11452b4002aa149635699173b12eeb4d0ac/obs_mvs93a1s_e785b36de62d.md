---
type: file_edit
title: Patch notification script to log osascript output
description: Modifying polymicro-path-failover script for better observability
resource: agentmemory://observation/obs_mvs93a1s_e785b36de62d
tags: ["shell scripting", "logging", "osascript", "redirection", "file_edit"]
timestamp: 2026-10-28T15:09:44.988317+00:00
source: agentmemory
session_id: local-acc7b1b28c8606c1208207b194b2e11452b4002aa149635699173b12eeb4d0ac
importance: 5
confidence: 1
---
# Summary

The script was patched to redirect stdout and stderr of the osascript command to a log file instead of /dev/null. This change allows for post-hoc verification of whether the user interacted with or viewed the system alert.

## Facts
- Target file: /Users/davec/.hermes/profiles/systems/cache/scratch/polymicro-path-failover
- Changed redirection from /dev/null to $LOG
- Reason: Capture osascript button clicks and errors to verify if user saw the alert

## Concepts
- shell scripting
- logging
- osascript
- redirection

## Files
- `/Users/davec/.hermes/profiles/systems/cache/scratch/polymicro-path-failover`

_Importance: 5 · Confidence: 1_
