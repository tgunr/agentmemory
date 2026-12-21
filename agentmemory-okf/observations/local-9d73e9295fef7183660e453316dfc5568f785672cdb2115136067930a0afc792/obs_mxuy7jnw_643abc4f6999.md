---
type: CommandRun
title: Searched approval module for 'always' consent patterns
description: Ran grep in ~/.hermes/hermes-agent/approval/*.py
resource: agentmemory://observation/obs_mxuy7jnw_643abc4f6999
tags: ["approval system", ""always" consent choice / permanent approval", "Hermes agent safety layer", "commandrun"]
timestamp: 2026-12-19T21:47:51.500350+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 4
confidence: 1
---
# Summary

A terminal command searched the Hermes agent approval module for references to the 'always' consent choice and related patterns. The results confirm 'always' is a first-class consent answer representing permanent/saved approval, handled across gate, prompt, provenance, slash confirm, and gateway wait modules. This matters for understanding how permanent approvals are persisted and validated in the agent's safety layer.

## Facts
- Command searched for 'always', "always", approved_patterns, and save.*approv across approval Python files
- Matches found in gate.py, gateway_wait.py, prompt.py, provenance.py, and slash_confirm.py
- gate.py line 957: CONSENT_ANSWERS = frozenset({"once", "session", "always"})
- prompt.py line 172: guards 'always' decision with allow_permanent check
- provenance.py lines 32-34: defines 'always' as permanent saved approval; session and always both approve keys
- slash_confirm.py lines 132-133: Choice Literal type is ("once", "always", "cancel")
- Command exit code 0, is_error false, duration 439ms

## Concepts
- approval system
- "always" consent choice / permanent approval
- Hermes agent safety layer

## Files
- `~/.hermes/hermes-agent/approval/gate.py`
- `~/.hermes/hermes-agent/approval/gateway_wait.py`
- `~/.hermes/hermes-agent/approval/prompt.py`
- `~/.hermes/hermes-agent/approval/provenance.py`
- `~/.hermes/hermes-agent/approval/slash_confirm.py`

_Importance: 4 · Confidence: 1_
