---
type: CommandRun
title: Execute nightly index script
description: Running a background bash script via terminal
resource: agentmemory://observation/obs_mxn2jbk2_bbc0f788ddc0
tags: ["background process", "cron job", "nightly indexing", "shell scripting", "commandrun"]
timestamp: 2026-12-14T09:26:49.922928+00:00
source: agentmemory
session_id: local-a6fdea4d157e8e4714780b9d5deae37369991bed0030e844c5694cb83befd216
importance: 4
confidence: 1
---
# Summary

The nightly OKF indexing script was triggered as a background process. Because it is running in a stateless/cron context, results must be retrieved via polling or waiting on the session ID.

## Facts
- Command executed: bash /Users/davec/.hermes/scripts/nightly_okf_index.sh
- Process PID: 68411
- Session ID: proc_f0bbc79aea22
- The command was executed in the background with notify set to true

## Concepts
- background process
- cron job
- nightly indexing
- shell scripting

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 4 · Confidence: 1_
