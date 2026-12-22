---
type: FileRead
title: Viewed launchd ground truth probe script for service debugging
description: skill_view retrieved service-debugging skill content
resource: agentmemory://observation/obs_muur0zl7_f648dc58703a
tags: ["launchd", "service debugging", "Python environment probing", "ground truth environment", "fileread"]
timestamp: 2026-10-05T04:27:41.224569+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A skill_view call retrieved the service-debugging skill, revealing scripts/launchd_ground_truth_probe.sh. This bash script launches a diagnostic Python probe under launchd to capture the service's true interpreter environment rather than the shell's modified one. It bootstraps a temporary launchd plist, runs the probe, and exits immediately so the caller can poll the output JSON separately.

## Facts
- Script path: scripts/launchd_ground_truth_probe.sh
- Script boots a launchd job labelled local.hermes.verify.probe.<pid> to run a Python probe
- Purpose: obtain ground truth about the service's environment (sys.executable, sys.prefix, sys.path, imports) unaffected by shell PYTHONPATH/VIRTUAL_ENV rewrites
- Usage: bash scripts/launchd_ground_truth_probe.sh <probe.py> <out.json> [python] [KEY=VALUE ...]
- Returns immediately; caller polls <out.json> in a separate call; cleans up plist but leaves output and logs

## Concepts
- launchd
- service debugging
- Python environment probing
- ground truth environment

## Files
- `scripts/launchd_ground_truth_probe.sh`

_Importance: 5 · Confidence: 1_
