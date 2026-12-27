---
type: FileRead
title: Read MoA config normalization and preset validation logic
description: Inspected moa_config.py lines 201 onward for preset cleaning, validation, and fanout behavior
resource: agentmemory://observation/obs_muo1wiou_b55507d6e5ed
tags: ["Mixture of Agents config", "MoA preset normalization", "preset validation", "fanout cadence", "degraded reference policy", "legacy flat config migration", "fileread"]
timestamp: 2026-09-30T11:57:45.186810+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 3
confidence: 1
---
# Summary

The read exposed how named MoA presets are normalized and validated, including reference-model and aggregator cleaning, degraded-advisor policy, and advisor fanout cadence. It also shows legacy flat configuration being promoted to the default preset. The output truncated before the rest of default preset resolution.

## Facts
- Lines 201-209 validate presets by checking each reference slot with _slot_problem and validating the aggregator; if every reference slot has an issue, it adds a problem that the preset needs at least one complete reference model.
- _normalize_preset returns enabled, reference_models, aggregator, reference_temperature, aggregator_temperature, reference_timeout, degraded_reference_policy, and fanout; enabled defaults to True and reference_models fall back to _default_reference_models when cleaning removes all entries.
- The aggregator defaults to deepcopy(DEFAULT_MOA_AGGREGATOR) when cleaned result is empty; temperatures use _coerce_number and reference_timeout uses _coerce_reference_timeout.
- degraded_reference_policy defaults to loud and accepts loud or silent, with unknown values falling back to loud; a comment says None for temperature means do not send it and the provider default applies.
- Fanout semantics are user_turn by default, running advisors once per user turn as the cheapest original MoA shape (#67199); per_iteration reruns when the advisory view changes, tracking live task state at higher advisor spend; every_n with N at least 2 runs on the first iteration of each user turn and every Nth iteration after, reusing cached guidance in between; a mapping form is normalized to the canonical string.
- _FLAT_PRESET_KEYS lists reference_models, aggregator, reference_temperature, aggregator_temperature, reference_timeout, degraded_reference_policy, fanout, and enabled; normalize_moa_config builds presets from a presets dict, strips names, skips empty names, and promotes legacy flat config to DEFAULT_MOA_PRESET_NAME when no presets exist.
- default_preset is read and validated against available presets, falling back to the first preset; the output was truncated after that resolution.

## Concepts
- Mixture of Agents config
- MoA preset normalization
- preset validation
- fanout cadence
- degraded reference policy
- legacy flat config migration

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/moa_config.py`

_Importance: 3 · Confidence: 1_
