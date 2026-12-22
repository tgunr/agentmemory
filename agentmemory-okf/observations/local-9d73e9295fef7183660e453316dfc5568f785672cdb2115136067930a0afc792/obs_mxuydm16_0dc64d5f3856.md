---
type: FileRead
title: Read approval gate source lines 740-769
description: gate.py read via read_file tool, offset 740 limit 30
resource: agentmemory://observation/obs_mxuydm16_0dc64d5f3856
tags: ["approval gate", "unattended contexts", "command execution control", "aprobación de puerta de acceso", "fileread"]
timestamp: 2026-12-19T21:52:34.506663+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 5
confidence: 1
---
# Summary

Read lines 740-769 of the Hermes approval gate module. The section shows the result construction for pending approval requests and the beginning of the _Unattended dataclass that defines how non-interactive contexts (single query, cron, unattended) are handled. This reveals the approval gating architecture used to control command execution.

## Facts
- File path: /home/davec/.hermes/hermes-agent/approval/gate.py
- Total lines: 1657, file size: 89556 bytes
- Read lines 740-769 (30 lines starting at offset 740)
- Read status: ok, duration 37ms, no error
- Code constructs result dict with approved, pattern_key, status, approval_pending, command, description, message fields
- Supports smart_denied and one_shot flags to restrict allow_session/allow_permanent
- _Unattended dataclass handles non-interactive contexts: single_query, cron, unattended
- Warning instructs user not to re-run, rephrase, or re-issue the command variant

## Concepts
- approval gate
- unattended contexts
- command execution control
- aprobación de puerta de acceso

## Files
- `/home/davec/.hermes/hermes-agent/approval/gate.py`

_Importance: 5 · Confidence: 1_
