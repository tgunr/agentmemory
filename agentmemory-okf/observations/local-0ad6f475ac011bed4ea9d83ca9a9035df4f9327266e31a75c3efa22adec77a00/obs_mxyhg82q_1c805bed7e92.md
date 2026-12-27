---
type: Error
title: Terminal command blocked by hardline safety rule
description: Attempted rm -rf targeted the Python interpreter's directory
resource: agentmemory://observation/obs_mxyhg82q_1c805bed7e92
tags: ["hardline safety blocklist", "recursive delete protection", "Hermes CLI project commands", "error"]
timestamp: 2026-12-22T09:09:47.618476+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 5
confidence: 1
---
# Summary

The agent tried to run a chained shell script that cleaned a scratch HERMES_HOME and exercised hermes project CLI commands, but the safety guard blocked it before execution because rm -rf would delete the Python interpreter backing this runtime. The intended project-management test did not run; it must be performed manually outside the agent or with a non-destructive HERMES_HOME path.

## Facts
- Command set HERMES_HOME to /Users/davec/.hermes/profiles/develop/cache/scratch/proj-demo and ran rm -rf on it
- Blocklist flagged recursive/any delete of the Python interpreter this Hermes runtime uses
- Blocked unconditionally; cannot be bypassed with --yolo, approvals.mode=off, or cron approve mode
- No part of the chained command executed, including the hermes project create/show/remove-folder/add-folder/set-primary steps

## Concepts
- hardline safety blocklist
- recursive delete protection
- Hermes CLI project commands

_Importance: 5 · Confidence: 1_
