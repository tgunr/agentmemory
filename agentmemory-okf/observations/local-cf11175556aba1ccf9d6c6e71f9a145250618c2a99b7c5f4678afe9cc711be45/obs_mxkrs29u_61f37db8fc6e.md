---
type: CommandRun
title: Inspect Hermes update log
description: Analyzing recent update history and process status
resource: agentmemory://observation/obs_mxkrs29u_61f37db8fc6e
tags: ["software update lifecycle", "git autostash", "process supervision", "hermes update", "commandrun"]
timestamp: 2026-12-12T18:50:09.666376+00:00
source: agentmemory
session_id: local-cf11175556aba1ccf9d6c6e71f9a145250618c2a99b7c5f4678afe9cc711be45
importance: 4
confidence: 1
---
# Summary

The user inspected the Hermes update log to understand the status of a recent update. The logs reveal that the update process was waiting on a long-running agent process (PID 11416) and that a version mismatch/revert occurred.

## Facts
- Hermes updated from v0.23.4+493.g8e39a23 to v0.22.5+3100.g97b7187 (downgrade/revert detected)
- The update process was delayed because it was waiting for an active work unit (PID 11416) to finish
- A git autostash entry from 2026-11-23 is still present: stash@{0}
- The agent is running from a fork: git@github.com:tgunr/hermes-agent.git

## Concepts
- software update lifecycle
- git autostash
- process supervision
- hermes update

## Files
- `~/.hermes/logs/update.log`

_Importance: 4 · Confidence: 1_
