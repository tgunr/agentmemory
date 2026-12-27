---
type: CommandRun
title: Verified MOA config after longcat fix
description: Checked free-mix refs and disabled all-free-cloud preset
resource: agentmemory://observation/obs_muo2j7s8_bf1078ce4936
tags: ["MOA config", "model presets", "reference models", "longcat model update", "commandrun"]
timestamp: 2026-09-30T12:15:24.158555+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 4
confidence: 1
---
# Summary

The command verified the updated free-mix preset while showing the legacy flat reference_models were intentionally left untouched. It also confirmed the disabled all-free-cloud preset uses different reference models and a kilocode aggregator.

## Facts
- Command ran in ~/.hermes and copied config.yaml to /tmp/config.yaml.after-longcat-fix.
- free-mix reference_models are nous stepfun/step-3.7-flash:free, nous meituan/longcat-2.5-preview:free, and kilocode kilo-auto/free.
- Legacy top-level moa.reference_models remains unchanged as nous stepfun/step-3.7-flash:free, nous meituan/longcat-2.0:free, and kilocode kilo-auto/free.
- moa.default_preset is free-mix.
- all-free-cloud is disabled and has refs tencent/hy3:free and kilocode poolside/laguna-s-2.1:free.
- all-free-cloud aggregator is kilocode stepfun/step-3.7-flash:free.
- Hermes warned that moa.presets.all-free-cloud is not a recognized config key, though the value was read from the file.

## Concepts
- MOA config
- model presets
- reference models
- longcat model update

## Files
- `~/.hermes/config.yaml`
- `/tmp/config.yaml.after-longcat-fix`

_Importance: 4 · Confidence: 1_
