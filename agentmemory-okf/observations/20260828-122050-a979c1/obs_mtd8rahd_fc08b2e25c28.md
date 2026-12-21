---
type: file_write
title: Wrote bash regression script for projects.py --no-cd behavior
description: Test harness comparing default project-switch output against --no-cd output using temp YAML registry
resource: agentmemory://observation/obs_mtd8rahd_fc08b2e25c28
tags: ["bash regression test harness", "CLI project switching", "no-cd flag behavior", "CD marker output", "sqlite3 session lookup", "HERMES_PROJECT_FILE environment variable", "file_write"]
timestamp: 2026-08-28T17:44:28.367042+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 4
confidence: 1
---
# Summary

A test script was written to verify that `projects.py use epoxy` prints a CD: marker by default but suppresses it when --no-cd is passed. It uses a copied registry file and an existing session to isolate the check. This matters because the CD behavior affects whether the CLI switches the shell's working directory.

## Facts
- Script created at /tmp/nocd_check.sh (891 bytes) and verified written; resolved path /private/tmp/nocd_check.sh.
- Script runs ~/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py with HERMES_HOME=/tmp and HERMES_PROJECT_FILE=/tmp/reg_nocd.yaml.
- It copies /tmp/reg_ref.yaml to /tmp/reg_nocd.yaml, then runs `use epoxy` with a session ID from /tmp/state_ref.db (first row of sessions table), once with --note "cd test" and once with --note "no-cd test" plus --no-cd.
- It prints first 10 lines of each run and counts lines starting with "^CD:" via grep -c for both default and --no-cd invocations.
- Script uses set -e and unsets HERMES_PROJECT_FILE before defining it.

## Concepts
- bash regression test harness
- CLI project switching
- no-cd flag behavior
- CD marker output
- sqlite3 session lookup
- HERMES_PROJECT_FILE environment variable

## Files
- `/tmp/nocd_check.sh`

_Importance: 4 · Confidence: 1_
