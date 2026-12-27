---
type: Error
title: Terminal command failed due to invalid notify parameter type
description: Post-tool-call hook with background Python batch DXF classification
resource: agentmemory://observation/obs_mulnaz2m_7657b2e79ccb
tags: ["terminal command parameter validation", "DXF batch classification", "preview image generation", "error"]
timestamp: 2026-09-28T19:33:33.066843+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 3
confidence: 1
---
# Summary

A background terminal command intended to classify DXF samples and generate preview images in batches of 100 was rejected before execution because the notify parameter was supplied as the string "True" rather than a boolean or a list of output-pattern strings. The error message specifies the accepted formats, so no files were processed and no previews were generated.

## Facts
- Tool: terminal, hook: post_tool_call
- Command attempted to run a Python heredoc that batch-classifies DXF files and generates preview PNGs
- Source directory: ~/Desktop/DXF/Samples/DXF (excluding _colorized.dxf files)
- Output directory: ~/Desktop/DXF/dxf-out
- Classifier script: ~/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py
- Batch size: 100 files per subprocess call
- notify was passed as string "True" instead of boolean true/false or a list of strings
- Error returned: notify must be true/false (notify on exit) or a list of strings (notify on output pattern match)
- Command did not execute; no DXF files were processed

## Concepts
- terminal command parameter validation
- DXF batch classification
- preview image generation

## Files
- `~/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py`
- `~/Desktop/DXF/Samples/DXF`
- `~/Desktop/DXF/dxf-out`

_Importance: 3 · Confidence: 1_
