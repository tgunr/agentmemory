---
type: CommandRun
title: Inspect PrusaSlicer XL preset identifiers
description: Grep id and kind fields from XL printer, tool, and print presets
resource: agentmemory://observation/obs_mwjid9kq_b3903ba629a7
tags: ["YAML presets", "configuration schema", "printer presets", "commandrun"]
timestamp: 2026-11-16T16:59:14.230435+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 3
confidence: 1
---
# Summary

The command inspects the structure of YAML presets for the XL printer series. It retrieves the 'id' and 'kind' metadata to understand how presets are categorized and referenced within the PrusaSlicer configuration system.

## Facts
- preset-printer-xl.yaml contains id: '*default_print_XL*' and kind: printer
- preset-tool-xl.yaml contains id: '*common XL*' and kind: tool_print
- preset-print-xl.yaml contains id: '*default_toolprint_XL*' and kind: print
- Presets use both human-readable names (e.g., '*default_print_XL*') and encoded/randomized IDs

## Concepts
- YAML presets
- configuration schema
- printer presets

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/local/prusa-research-fff/PrusaResearch/preset-printer-xl.yaml`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/local/prusa-research-fff/PrusaResearch/preset-tool-xl.yaml`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/presets/local/prusa-research-fff/PrusaResearch/preset-print-xl.yaml`

_Importance: 3 · Confidence: 1_
