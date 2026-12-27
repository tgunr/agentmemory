---
type: CommandRun
title: Corrected audit passes; dry-run assertion fails on non-command lines
description: Terminal execution of qc-seven3.py and qc-dryrun.py
resource: agentmemory://observation/obs_muuqduj8_ea60d7899867
tags: ["Python interpreter audit", "transitive stdlib check", "argv[0] transform", "dry-run config validation", "hermes actions", "commandrun"]
timestamp: 2026-10-05T04:09:41.586656+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 4
confidence: 1
---
# Summary

The corrected audit script validated all 7 hermes actions across 3 Python interpreters, with all compiling successfully and routing decisions to SYSPY (/usr/bin/python3). The subsequent dry-run script compared argv[0]-only transforms against live config but crashed with an AssertionError because it detected non-command lines in the diff scope, violating its assertion that only command: lines may be touched.

## Facts
- Audit VERDICT: all 7 actions (action, am, classify, session-merge, session-move, session-transfer, token-audit) PASS compile:OK across SYSPY, TOOLS, VENV interpreters
- classify reports missing(guarded):hermes_constants on all interpreters
- All 7 decisions route to SYSPY (/usr/bin/python3); output written to /tmp/qc-seven-final.json
- Dry-run live config sha256 = 678284a8a37939be; dry-run copy sha256 = 380bd73be940b9d1
- Dry-run intended 7 changes: 7 removed lines, 7 added lines (must both be exactly 7)
- Dry-run failed: AssertionError at /tmp/qc-dryrun.py line 85: "non-command line touched"
- AUDIT rc=0, DRYRUN rc=1

## Concepts
- Python interpreter audit
- transitive stdlib check
- argv[0] transform
- dry-run config validation
- hermes actions

## Files
- `/tmp/qc-seven3.py`
- `/tmp/qc-dryrun.py`
- `/tmp/qc-seven-final.json`
- `/tmp/qc-dryrun-copy.yaml`

_Importance: 4 · Confidence: 1_
