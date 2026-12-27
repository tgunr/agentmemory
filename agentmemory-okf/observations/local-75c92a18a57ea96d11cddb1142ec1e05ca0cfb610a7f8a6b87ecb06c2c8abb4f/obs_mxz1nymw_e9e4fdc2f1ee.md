---
type: CommandRun
title: Inspected Hermes processes and profile cron jobs
description: Terminal command listing hermes-related processes and checking cron job configs
resource: agentmemory://observation/obs_mxz1nymw_e9e4fdc2f1ee
tags: ["process inspection", "cron job configuration", "hermes agent", "Python subprocess", "commandrun"]
timestamp: 2026-12-22T18:35:40.952403+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

A terminal command inspected running hermes processes and checked for cron job configuration files across three profiles. Multiple hermes kernel runner and plugin host processes were active, with one consuming notable CPU under a shell supervisor. The systems profile contains two cron jobs while ctc and free have none.

## Facts
- Five hermes-related processes were running, all using python3.14.9 from /home/davec/.hermes/tools/python-3.14.9+20261021-linux-x64/bin/python3
- PID 2976847 used 50.3% CPU and 1.0% memory via python3 -I -c, supervised by /bin/sh process_supervisor.sh (PID 2982179)
- Profile cron job counts: systems has 2 jobs; ctc and free have no jobs.json
- Command exit code was 0 with no error
- Command was flagged for script execution via -c flag and auto-approved by a saved user 'always' approval

## Concepts
- process inspection
- cron job configuration
- hermes agent
- Python subprocess

## Files
- `/home/davec/.hermes/tools/python-3.14.9+20261021-linux-x64/bin/python3`
- `/home/davec/.hermes/cache/scratch/hermes_kernel_biw1g92v/hermes_kernel_runner.py`
- `/home/davec/.hermes/cache/scratch/hermes_kernel_x9llk4li/hermes_kernel_runner.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/process_supervisor.sh`
- `~/.hermes/profiles/systems/cron/jobs.json`
- `~/.hermes/profiles/ctc/cron/jobs.json`
- `~/.hermes/profiles/free/cron/jobs.json`

_Importance: 4 · Confidence: 1_
