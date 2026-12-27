---
type: CommandRun
title: hermes cron edit help output and script check
description: Terminal command listing script permissions and cron edit CLI options
resource: agentmemory://observation/obs_muuwwhp2_e40014fb430c
tags: ["hermes cron", "cron job editing", "CLI help", "hermes-okf-mirror script", "commandrun"]
timestamp: 2026-10-05T07:12:09.107749+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 4
confidence: 1
---
# Summary

The user executed a terminal command to verify the existence and permissions of a hermes mirror script, then retrieved the help text for the hermes cron edit subcommand. This reveals the full set of configurable options for editing scheduled cron jobs, including schedule, prompt, delivery targets, skills, script, agent behavior, continuity, monitoring, work directory, model settings, and interpreter.

## Facts
- Script /Users/davec/.hermes/scripts/hermes-okf-mirror.sh exists with permissions -rwx--x--x@, owner davec:staff, 1124 bytes, dated Jul 22 10:28
- hermes cron edit --help shows usage: hermes cron edit [-h] [--schedule SCHEDULE] [--prompt PROMPT] [--name NAME] [--deliver DELIVER] [--failure-deliver FAILURE_DELIVER] [--repeat REPEAT] [--skill SKILLS] [--add-skill ADD_SKILLS] [--remove-skill REMOVE_SKILLS] [--clear-skills] [--script SCRIPT] [--no-agent] [--agent] [--continuity] [--no-continuity] [--monitor-script MONITOR_SCRIPT] [--monitor-url MONITOR_URL] [--workdir WORKDIR] [--model MODEL] [--pin | --unpin] [--provider MODEL_PROVIDER] [--reasoning-effort REASONING_EFFORT] [--interpreter INTERPRETER] job_id
- job_id is the required positional argument for hermes cron edit

## Concepts
- hermes cron
- cron job editing
- CLI help
- hermes-okf-mirror script

## Files
- `/Users/davec/.hermes/scripts/hermes-okf-mirror.sh`

_Importance: 4 · Confidence: 1_
