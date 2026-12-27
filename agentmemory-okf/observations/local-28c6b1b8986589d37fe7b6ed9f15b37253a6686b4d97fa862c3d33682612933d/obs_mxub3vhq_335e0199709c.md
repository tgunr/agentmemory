---
type: CommandRun
title: CanonicalSubmitParams class definition inspected
description: grep output from canonical_sessions.py via terminal command
resource: agentmemory://observation/obs_mxub3vhq_335e0199709c
tags: ["Pydantic model", "data contract", "canonical sessions", "commandrun"]
timestamp: 2026-12-19T11:01:09.038650+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 4
confidence: 1
---
# Summary

A terminal grep command inspected the CanonicalSubmitParams class definition in the Hermes agent contracts file, showing its inheritance from CanonicalSessionParams and its many submission-related fields for voice, attachments, clarify batch, and desktop composer presentation. The class spans lines 257-289 and defines optional typed fields with extensive inline comments describing their semantics.

## Facts
- Command: grep -n "class CanonicalSubmitParams" -A 40 tui_gateway/contracts/canonical_sessions.py | head -55
- CanonicalSubmitParams class defined at line 257 of tui_gateway/contracts/canonical_sessions.py
- Extends CanonicalSessionParams
- Fields include: text (str), submission_id, input_id, queued, interrupt_admission_id, attachments, finite, unattended, hermes_launched, surface, voice_context, interrupted, voice_turn, voice_aside
- Additional fields: display_kind, title_preview, turn_author, api_text, model_override, clarify_batch
- Command succeeded (exit_code 0, is_error false)

## Concepts
- Pydantic model
- data contract
- canonical sessions

## Files
- `~/.hermes/hermes-agent/tui_gateway/contracts/canonical_sessions.py`

_Importance: 4 · Confidence: 1_
