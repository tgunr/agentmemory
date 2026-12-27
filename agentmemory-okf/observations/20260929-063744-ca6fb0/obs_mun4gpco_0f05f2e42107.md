---
type: CommandRun
title: Manual CLI tests for --symmetrical option
description: Validated symmetric, asymmetric, plain ramp, and invalid ramp-rate cases
resource: agentmemory://observation/obs_mun4gpco_0f05f2e42107
tags: ["CLI validation", "mirror symmetry", "ramp color mode", "commandrun"]
timestamp: 2026-09-29T20:21:40.053269+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 6
confidence: 1
---
# Summary

The command exercised four dxf-colorize scenarios and confirmed expected behavior for symmetric color pairing, clean failure on asymmetric input, unchanged plain ramp output, and validation of ramp-rate bounds.

## Facts
- Symmetric drawing with --symmetrical matched 18/18 shapes on a 90.0-degree axis through (50.0, 45.4) and produced 9 distinct colors in ramp mode
- Asymmetric drawing with --symmetrical failed cleanly with message: no mirror-symmetry axis detected
- Plain ramp without --symmetrical produced 18 distinct colors
- Invalid --ramp-rate 120 was rejected with message: must be between 0 and 100
- All tested invocations reported exit=0 in the captured terminal output

## Concepts
- CLI validation
- mirror symmetry
- ramp color mode

## Files
- `dxf-colorize`

_Importance: 6 · Confidence: 1_
