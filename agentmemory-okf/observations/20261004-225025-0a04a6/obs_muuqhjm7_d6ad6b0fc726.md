---
type: file_write
title: Wrote macOS launchd plist for Hermes verification probe
description: Created /tmp/local.hermes.verify.why.plist to run Python probe at load
resource: agentmemory://observation/obs_muuqhjm7_d6ad6b0fc726
tags: ["launchd plist", "macOS launch agent", "Python probe script", "environment variable injection", "file_write"]
timestamp: 2026-10-05T04:12:34.061652+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

Wrote a macOS launchd property list that launches a Python probe script at load, redirecting stdout/stderr to /tmp logs and writing probe results to /tmp/hermes-why-result.json via the PROBE_OUT environment variable. This configures a local verification mechanism for Hermes.

## Facts
- Plist label: local.hermes.verify.why
- Program: /Users/davec/.venv/bin/python3 /tmp/hermes-why-probe.py
- RunAtLoad set to true
- Environment variable PROBE_OUT points to /tmp/hermes-why-result.json
- Resolved file path: /private/tmp/local.hermes.verify.why.plist
- 821 bytes written, verified true

## Concepts
- launchd plist
- macOS launch agent
- Python probe script
- environment variable injection

## Files
- `/tmp/local.hermes.verify.why.plist`

_Importance: 5 · Confidence: 1_
