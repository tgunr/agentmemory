---
type: CommandRun
title: Hermes cron edit help for delivery options
description: CLI help inspection in /home/davec
resource: agentmemory://observation/obs_mxu7qjod_fe4091b4aa1c
tags: ["Hermes cron CLI", "cron job delivery targets", "failure notification overrides", "catch-up missed runs", "CLI help", "commandrun"]
timestamp: 2026-12-19T09:26:48.349930+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 2
confidence: 1
---
# Summary

The agent checked the Hermes cron edit CLI help to confirm how to change a cron job's delivery target and failure-notice behavior. The output documented --deliver, --failure-deliver, --repeat, and catch-up settings, including how missed runs are handled and recorded. This is a routine CLI discovery step for configuring scheduled jobs.

## Facts
- Ran a terminal command in /home/davec to inspect hermes cron edit --help and filter the output for the --deliver section; it exited 0 with no error and took 3036 ms.
- The help shows --deliver DELIVER sets a new delivery target for a cron job.
- --failure-deliver FAILURE_DELIVER overrides the target for failure notices using the same grammar as --deliver; local suppresses failure notices and an empty string clears the override.
- --repeat REPEAT sets a new repeat count.
- --catch-up {on,off} controls missed runs while the machine was off: on runs once on return and off skips them; with off, missed runs are skipped and each is booked as a missed row in hermes cron runs.
- Default catch-up behavior is cron.catch_up_missed for recurring jobs; one-shot jobs skip catch-up.
- The surrounding help also exposes --name NAME, wrap-response modes, skill management, --script, and --no-agent/--agent options.

## Concepts
- Hermes cron CLI
- cron job delivery targets
- failure notification overrides
- catch-up missed runs
- CLI help

_Importance: 2 · Confidence: 1_
