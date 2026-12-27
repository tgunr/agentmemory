---
type: Observation
title: post-reboot-checklist skill viewed
description: skill_view for post-reboot-checklist
resource: agentmemory://observation/obs_mt7hj5rd_ee828456940e
tags: ["Hermes gateway restart verification", "TERMINAL_CWD leak", "macOS launchd environment", "post-reboot checklist", "observation"]
timestamp: 2026-08-24T17:03:28.486821+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 3
confidence: 1
---
# Summary

Viewed the post-reboot-checklist skill, which defines verification steps to run after a Hermes desktop or cli restart to catch TERMINAL_CWD environment leaks and confirm the gateway process cwd is on local APFS rather than Samba. The checklist uses gateway launch time as the restart signal and prescribes remediation via numeric-PID kill plus launchd KeepAlive respawn, with the marker reset only on full success.

## Facts
- Skill name: post-reboot-checklist
- Purpose: Verify TERMINAL_CWD leak and gateway cwd after Hermes desktop/cli restart on macOS/Darwin
- Trigger fires when gateway launch-time epoch differs from ~/.hermes/.last-hermes-start
- Checklist items: launchctl getenv TERMINAL_CWD, gateway cwd via lsof (expect dev 1,16 path /Users/davec), hermes mcp test agentmemory, SSH terminal backend cwd source verification
- Reset marker ~/.hermes/.last-hermes-start only if every item is PASS or FIXED; do not reset on FAIL
- Referenced paths: ~/.hermes/.last-hermes-start, ~/.hermes/config.yaml

## Concepts
- Hermes gateway restart verification
- TERMINAL_CWD leak
- macOS launchd environment
- post-reboot checklist

## Files
- `~/.hermes/.last-hermes-start`
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
