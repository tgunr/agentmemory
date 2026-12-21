---
type: CommandRun
title: Disable cron jobs using cost families failed on interactive prompt
description: Script found 4 matching jobs but aborted with EOFError before modifying jobs.json
resource: agentmemory://observation/obs_mtzdydnc_d22cd7a95d91
tags: ["cron jobs", "model cost control", "non-interactive execution", "EOFError", "jobs.json configuration", "commandrun"]
timestamp: 2026-09-13T05:40:53.002001+00:00
source: agentmemory
session_id: 20260913_003358_913bc6
importance: 5
confidence: 1
---
# Summary

The code identified four cron jobs using frontier or efficient model families so they could be disabled for token-cost control. It stopped at the interactive y/n confirmation with an EOFError in the non-interactive execution environment, so no backup or configuration write occurred. The disable operation must be rerun without interactive input or with confirmation supplied another way.

## Facts
- Target file: ~/.hermes/cron/jobs.json
- Script matched 4 jobs whose model or model_snapshot contains frontier, balanced, or efficient.
- Matches: a9b330e497a5 Morning briefing (model=kilo-auto/frontier, snapshot=None), 4146a8cc1cca Important-mail monitor (model=kilo-auto/frontier, snapshot=None), d83aeb5238b5 Workday start reminder (model=kilo-auto/frontier, snapshot=None), 5e2a5b13364c Delete old HF cache backup (model=None, snapshot=kilo-auto/efficient).
- Planned changes: set enabled=False, state=disabled, paused_at to current ISO timestamp, and paused_reason to "Disabled by user: model family disabled (frontier/balanced/efficient token-cost control)" for each job.
- Planned backup path: ~/.hermes/cron/jobs.json.bak-disable-kilo-models
- Failure: input('disable these? (y/n) ') raised EOFError in the non-interactive kernel before confirmation, so jobs.json was not backed up or modified.
- Execution context: remote reused kernel, execution_count=3, duration 14.35s.

## Concepts
- cron jobs
- model cost control
- non-interactive execution
- EOFError
- jobs.json configuration

## Files
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/jobs.json.bak-disable-kilo-models`

_Importance: 5 · Confidence: 1_
