---
type: file_write
title: Created launchd plist for non-determinism probe
description: macOS launch agent to run hermes-nondet-probe.py at load
resource: agentmemory://observation/obs_muuuriif_f44082a9a726
tags: ["launchd plist", "macOS launch agent", "non-determinism probe", "file_write"]
timestamp: 2026-10-05T06:12:17.652350+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A launchd plist was written to run a non-determinism verification probe script at load time, with logging and environment configuration. This sets up a macOS agent to execute the Python probe and capture results to a JSON file.

## Facts
- File path: /tmp/local.hermes.verify.nondet.plist (resolved to /private/tmp/...)
- Label: local.hermes.verify.nondet
- Runs /Users/davec/.venv/bin/python3 /tmp/hermes-nondet-probe.py via /bin/sh -c
- RunAtLoad enabled; stdout to /tmp/hermes-nondet.out.log, stderr to /tmp/hermes-nondet.err.log
- EnvironmentVariables: PROBE_OUT=/tmp/hermes-nondet-result.json, PATH includes venv and homebrew bins
- 873 bytes written, verified, no linter for plist files

## Concepts
- launchd plist
- macOS launch agent
- non-determinism probe

## Files
- `/tmp/local.hermes.verify.nondet.plist`

_Importance: 5 · Confidence: 1_
