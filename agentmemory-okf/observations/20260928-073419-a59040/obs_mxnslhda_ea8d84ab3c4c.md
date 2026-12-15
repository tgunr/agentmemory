---
type: CommandRun
title: Inspect hermes cron edit help flags
description: Searching for configuration options related to workdir, prompt, and delivery
resource: agentmemory://observation/obs_mxnslhda_ea8d84ab3c4c
tags: ["CLI help documentation", "cron jobs", "hermes cron", "task automation", "commandrun"]
timestamp: 2026-12-14T21:36:20.782718+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 3
confidence: 1
---
# Summary

The user executed a grep command on the 'hermes cron edit' help output to identify specific configuration flags. This was done to understand how to control the working directory, task prompts, and output delivery for scheduled jobs.

## Facts
- The --workdir flag sets the absolute path for the job and injects AGENTS.md
- The --prompt flag sets a new prompt or task instruction
- The --deliver flag sets a new delivery target
- The --failure-deliver flag allows overriding the target for failure notices

## Concepts
- CLI help documentation
- cron jobs
- hermes cron
- task automation

_Importance: 3 · Confidence: 1_
