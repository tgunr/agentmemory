---
type: discovery
title: View Post-Reboot Checklist Skill
description: Retrieving verification procedures for Hermes environment stability
resource: agentmemory://observation/obs_mw506jwy_afa40358645d
tags: ["environment variable leak", "launchd domain", "APFS vs SMB", "gateway process lifecycle", "post-reboot verification", "discovery"]
timestamp: 2026-11-06T13:21:21.487461+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

The user retrieved the 'post-reboot-checklist' skill, which contains specific diagnostic commands and procedures to verify the Hermes environment after a restart. This is critical for identifying environment variable leaks and incorrect working directory inheritance from macOS launchd or SMB mounts.

## Facts
- The checklist is triggered when the Hermes gateway process launch time differs from the stored epoch in ~/.hermes/.last-hermes-start.
- Key verification areas: TERMINAL_CWD leak (launchd), Gateway CWD (ensuring local APFS vs Samba), MCP config integrity, and SSH terminal backend CWD.
- The marker ~/.hermes/.last-hermes-start should only be reset on success (PASS or FIXED).
- A common issue identified is the re-injection of TERMINAL_CWD=/Volumes/davec via launchd.

## Concepts
- environment variable leak
- launchd domain
- APFS vs SMB
- gateway process lifecycle
- post-reboot verification

## Files
- `~/.hermes/.last-hermes-start`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
