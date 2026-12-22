---
type: FileRead
title: End-to-end lead classification pipeline module source
description: Python module implementing normalized-items-to-leads JSONL pipeline with URL invariant guard
resource: agentmemory://observation/obs_mxw284b0_7d9a312fc3f6
tags: ["JSONL pipeline", "lead classification", "URL hallucination guard", "invariant enforcement", "tipo de canalización JSONL", "fileread"]
timestamp: 2026-12-20T16:28:02.892979+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 5
confidence: 1
---
# Summary

Observed the source code of a pipeline module that loads normalized items from JSONL, classifies them into leads, enforces a no-hallucinated-URLs invariant, and writes structured leads as JSONL. The code includes error-tolerant JSONL reading, directory creation on write, and a URL guard that raises HallucinatedUrlError for invalid lead URLs. This matters because it defines the core data flow and safety invariant for lead generation.

## Facts
- Module docstring: end-to-end pipeline from normalized items JSONL to ranked leads JSONL; run is the CLI entry point
- HallucinatedUrlError(AssertionError) raised if any emitted lead URL is not an input item URL
- RunResult dataclass tracks input_count, lead_count, error_count, skipped_count, leads, and errors; has to_dict method
- load_items_jsonl reads JSONL, skips blank lines, reports malformed lines with line numbers, returns (items, errors)
- write_leads_jsonl writes leads as JSONL, creates parent directories, supports debug payloads via to_debug_dict
- assert_no_hallucinated_urls builds allowed URL set from items and validates every lead URL against it
- run function signature includes input_path, config, model_client, output_path, and threshold (truncated)
- Imports from .classifier (Item, ItemError, Lead, LeadClassifier), .model_client (ModelClient), .prompts (PromptSet)
- Output content was truncated at the threshold parameter of run

## Concepts
- JSONL pipeline
- lead classification
- URL hallucination guard
- invariant enforcement
- tipo de canalización JSONL

## Files
- `pipeline.py`

_Importance: 5 · Confidence: 1_
