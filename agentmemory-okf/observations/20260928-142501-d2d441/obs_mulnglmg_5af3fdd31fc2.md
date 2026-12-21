---
type: Error
title: Batch DXF classification script run failed on notify parameter
description: Terminal call created and launched a batched DXF classifier, but the tool rejected the notify argument.
resource: agentmemory://observation/obs_mulnglmg_5af3fdd31fc2
tags: ["DXF file classification", "batched subprocess execution", "JSONL logging", "error"]
timestamp: 2026-09-28T19:37:55.574454+00:00
source: agentmemory
session_id: 20260928_142501_d2d441
importance: 3
confidence: 1
---
# Summary

A Python script was written to run the CAD pattern classifier on DXF files twenty at a time and record results as JSONL. The command itself was launched, but the terminal tool rejected the request due to an invalid notify setting, so the run did not complete successfully through this call. The underlying batch script and paths remain available to rerun with a valid notify parameter.

## Facts
- Created script at /Users/davec/.hermes/cache/scratch/run_batches.py to process DXF files in batches of 20.
- Source directory is /Users/davec/Desktop/DXF/Samples/DXF and output directory is /Users/davec/Desktop/DXF/dxf-out.
- Uses Python at /Users/davec/.pyenv/versions/3.13.2/bin/python3 and classifier script /Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py with --preview.
- Logs each batch start, completion, failure, and final summary to /Users/davec/.hermes/cache/scratch/batch_log.jsonl.
- The terminal tool returned an error because the notify value was invalid: it must be true/false or a list of output-pattern strings.

## Concepts
- DXF file classification
- batched subprocess execution
- JSONL logging

## Files
- `/Users/davec/.hermes/cache/scratch/run_batches.py`
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py`

_Importance: 3 · Confidence: 1_
