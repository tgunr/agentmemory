---
type: CommandRun
title: Test backup system alert path via logger and journalctl
description: logger exists, but the filtered journalctl query returned rc=1
resource: agentmemory://observation/obs_mxu7hpud_2ec2a5013912
tags: ["journald", "logger", "alert path testing", "commandrun"]
timestamp: 2026-12-19T09:19:56.437279+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 4
confidence: 1
---
# Summary

The command tested whether a logger message can be retrieved from journald using the backup-system-check tag. Logger is installed, but journalctl did not return matching entries or could not access the journal, yielding rc=1.

## Facts
- Command ran from /home/davec and invoked /usr/bin/logger with tag backup-system-check.
- After a one-second delay, journalctl -t backup-system-check returned exit code 1.
- which logger resolved to /usr/bin/logger.
- The terminal tool itself exited with status 0.

## Concepts
- journald
- logger
- alert path testing

_Importance: 4 · Confidence: 1_
