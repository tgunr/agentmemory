---
type: file_edit
title: Update config.yaml with MOA presets
description: Staged changes in ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mubbiiby_a8ec9a89f1b0
tags: ["Mixture-of-Agents (MOA)", "model orchestration", "multi-model aggregation", "configuration presets", "file_edit"]
timestamp: 2026-09-21T14:05:47.467563+00:00
source: agentmemory
session_id: 20260921_090459_65d161
importance: 7
confidence: 1
---
# Summary

The user has staged changes to the Hermes configuration to implement Mixture-of-Agents (MOA) functionality. This introduces multi-model orchestration with specific presets for free-tier cloud models.

## Facts
- Added a new 'moa' (Mixture-of-Agents) configuration section.
- Defined several MOA presets: 'free-mix', 'all-free-cloud', and 'default'.
- 'free-mix' preset uses stepfun/step-3.7-flash, meituan/longcat-2.0, and kilo-auto/free as reference models.
- Set 'kilocode' as the default aggregator for the new MOA configuration.
- Updated agent personality text formatting (whitespace changes).

## Concepts
- Mixture-of-Agents (MOA)
- model orchestration
- multi-model aggregation
- configuration presets

## Files
- `~/.hermes/config.yaml`

_Importance: 7 · Confidence: 1_
