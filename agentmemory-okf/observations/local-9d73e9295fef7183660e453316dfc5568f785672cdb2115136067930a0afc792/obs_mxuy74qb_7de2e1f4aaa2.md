---
type: CommandRun
title: Searched for always/allow_permanent in gateway session files
description: Terminal grep on ~/.hermes/hermes-agent returned exit code 1
resource: agentmemory://observation/obs_mxuy74qb_7de2e1f4aaa2
tags: ["allow_permanent", "session pending controls", "confirm prompt opt-out", "platform allowlist", "commandrun"]
timestamp: 2026-12-19T21:47:32.147242+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 5
confidence: 1
---
# Summary

A terminal command searched the Hermes agent gateway files for references to permanent approval and "always" confirmation behavior. It found allow_permanent logic tied to the 'always' choice in session_ancillary.py and a corresponding check in session_pending_controls.py, but no approval/permanent/allowlist files exist on disk under ~/.hermes. The command exited with code 1 despite producing output.

## Facts
- Command searched session_ancillary.py and session_pending_controls.py for "always", "approvals?.json", "approved", "allowlist", "permanent"
- session_ancillary.py:285: 'allow_permanent': 'always' in prompt['choices']
- session_ancillary.py:418-501 references 'always' parameter and _OPT_OUT_DETAIL for confirm prompt on/off state
- session_ancillary.py:514 mentions a platform allowlist
- session_pending_controls.py:26 checks data.get('allow_permanent', True) and not data.get('smart_denied', False)
- ls -a ~/.hermes | grep -iE 'approv|perm|allow' returned no matching files on disk
- Command exit_code: 1, status: error, duration_ms: 214

## Concepts
- allow_permanent
- session pending controls
- confirm prompt opt-out
- platform allowlist

## Files
- `~/.hermes/hermes-agent/gateway/session_ancillary.py`
- `~/.hermes/hermes-agent/gateway/session_pending_controls.py`

_Importance: 5 · Confidence: 1_
