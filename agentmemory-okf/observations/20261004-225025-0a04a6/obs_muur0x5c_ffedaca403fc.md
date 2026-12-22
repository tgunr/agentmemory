---
type: file_write
title: Wrote launchd ground truth probe script
description: skill_manage wrote service-debugging script to scripts/launchd_ground_truth_probe.sh
resource: agentmemory://observation/obs_muur0x5c_ffedaca403fc
tags: ["launchd bootstrap/bootout", "service environment debugging", "launchd_ground_truth_probe", "sys.executable ground truth", "file_write"]
timestamp: 2026-10-05T04:27:38.061121+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A diagnostic shell script was written that spawns a Python probe under launchd to obtain ground truth about the service interpreter environment, avoiding shell-inherited PYTHONPATH/VIRTUAL_ENV contamination. The script bootstraps a temporary launchd plist, runs the probe asynchronously, and leaves output JSON plus stdout/stderr logs for later polling.

## Facts
- File written: scripts/launchd_ground_truth_probe.sh
- Action: write_file under skill_manage service-debugging operation
- Script boots a launchd job labelled local.hermes.verify.probe.<pid> to run a diagnostic Python script
- Probe captures sys.executable, sys.prefix, sys.path, and imports under a clean launchd environment
- Script accepts probe.py, out.json, optional interpreter path, and KEY=VALUE env vars
- Returns immediately; caller polls out.json in a separate call; cleans up plist but leaves logs

## Concepts
- launchd bootstrap/bootout
- service environment debugging
- launchd_ground_truth_probe
- sys.executable ground truth

## Files
- `scripts/launchd_ground_truth_probe.sh`

_Importance: 5 · Confidence: 1_
