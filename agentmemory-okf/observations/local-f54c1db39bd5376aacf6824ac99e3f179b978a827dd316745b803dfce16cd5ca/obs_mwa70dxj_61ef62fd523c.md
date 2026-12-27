---
type: FileRead
title: Post-Hermes Restart Verification Checklist
description: Viewed post-reboot-checklist skill content for Hermes desktop/cli restart verification
resource: agentmemory://observation/obs_mwa70dxj_61ef62fd523c
tags: ["Hermes restart verification", "TERMINAL_CWD leak", "gateway cwd APFS vs Samba", "launchd environment", "fileread"]
timestamp: 2026-11-10T04:31:21.985913+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

The agent viewed the post-reboot-checklist skill, an operational procedure executed after Hermes desktop/cli restarts. It verifies that the TERMINAL_CWD environment leak (re-injected by launchd at login) is cleared, the gateway process runs from local APFS rather than Samba, MCP config loads cleanly without mcp-router, and the SSH terminal backend cwd source is correct. The marker file ~/.hermes/.last-hermes-start is reset only on full success to prevent re-firing within the same Hermes instance.

## Facts
- Skill name: post-reboot-checklist; runs after Hermes desktop OR cli restart to verify TERMINAL_CWD leak and gateway cwd
- Trigger fires when gateway launch-time epoch differs from ~/.hermes/.last-hermes-start; OS boot time alone is not sufficient
- Checklist item 1: TERMINAL_CWD must be empty via launchctl getenv; if set, unset it (PR#49153)
- Checklist item 2: gateway cwd must be APFS device 1,16 at /Users/davec, not Samba 55,47 /Volumes/davec
- Checklist item 3: MCP config must load cleanly; agentmemory must show ✓ Connected; mcp-router must be absent from enabled servers
- Checklist item 4: SSH terminal backend source cwd must not carry TERMINAL_CWD; config cwd must be /Users/davec; /Users/davec and /Volumes/davec must be different filesystems
- Reset ~/.hermes/.last-hermes-start marker only if every item is PASS or FIXED; do not reset if any item is FAIL

## Concepts
- Hermes restart verification
- TERMINAL_CWD leak
- gateway cwd APFS vs Samba
- launchd environment

## Files
- `~/.hermes/.last-hermes-start`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
