---
type: FileRead
title: Read Hermes MoA configuration presets
description: Read first 30 of 1219 lines from /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_muo10vh5_3eb6b1a7565f
tags: ["MoA mixture-of-agents", "model presets", "aggregator routing", "reference model fanout", "config.yaml", "fileread"]
timestamp: 2026-09-30T11:33:08.821772+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 3
confidence: 1
---
# Summary

The config defines a mixture-of-agents (MoA) setup with a default free-mix preset that combines several free reference models behind a kilocode aggregator. The reading was truncated after 30 lines, so the remaining presets or settings in the 1219-line file were not yet inspected.

## Facts
- The file /Users/davec/.hermes/config.yaml has 1219 lines and is 29321 bytes; the read covered lines 1-30 with truncation indicated.
- moa.default_preset is set to free-mix.
- The free-mix preset is enabled and uses reference models: nous/stepfun/step-3.7-flash:free, nous/meituan/longcat-2.0:free, and kilocode/kilo-auto/free, all enabled.
- The free-mix aggregator is kilocode/kilo-auto/free; max_tokens is 4096, reference_max_tokens is 600, and fanout is user_turn.
- degraded_reference_policy for free-mix is set to loud.
- A second preset, all-free-cloud, is disabled; its references include nous/tencent/hy3:free and kilocode/poolside/laguna-s-2.1:free.

## Concepts
- MoA mixture-of-agents
- model presets
- aggregator routing
- reference model fanout
- config.yaml

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
