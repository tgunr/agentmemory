---
type: FileRead
title: Read config.py brain, safety, pointer, and voice settings
description: Lines 200-360 of src/freefall/config.py
resource: agentmemory://observation/obs_mxw0tx29_2e7ca233f0d8
tags: ["configuration dataclass", "safety policy", "pointer lane", "voice transcription", "fileread"]
timestamp: 2026-12-20T15:49:00.705102+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

The command displayed a later section of the Freefall configuration dataclass. It documents default brain, safety, pointer, and voice settings, including risk fast-path behavior, confirmation requirements, pointer guard limits, and transcription timing.

## Facts
- exclude_bundle_ids defaults to an empty list
- Brain settings include max_turns=0 with mode-dependent semantics, max_seconds=120.0, max_tokens=600, frames_per_turn=1, app_response_timeout_s=1.5, and coordinate_space="auto"
- Safety settings include risk_threshold=0.6, risk_timeout_s=2.5, risk_check="mutating", risk_fast_path=True, confirmations=True, empty allowed_providers/allowed_deciders lists, and drive_allowed=False
- Pointer settings include pointer="", dexter_url="", pointer_max_seconds=20.0, pointer_max_presses=2, pointer_guard_box="", and dexter_allow_cleartext=False
- Voice settings include stt="openai:gpt-4o-mini-transcribe", stt_language="", and partial_every_s=1.0

## Concepts
- configuration dataclass
- safety policy
- pointer lane
- voice transcription

## Files
- `src/freefall/config.py`

_Importance: 3 · Confidence: 1_
