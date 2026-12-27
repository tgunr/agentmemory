---
type: Observation
title: Opportunity scanner classifier and lead scorer documentation
description: Tool result describing CLI, input/output schemas, scoring, prompts, and Python API for opportunity_scanner
resource: agentmemory://observation/obs_mxw2kviu_b5234bd3adf4
tags: ["opportunity scanner", "lead scoring", "JSONL", "deterministic heuristic", "prompt versioning", "Python API", "hallucination guard", "observation"]
timestamp: 2026-12-20T16:37:58.038265+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 6
confidence: 1
---
# Summary

The tool result provided the specification for the opportunity_scanner classifier and lead scorer, covering CLI usage, JSON schemas, deterministic score weights, versioned prompts, and the Python API. It matters because implementing or correctly invoking the classifier requires matching these exact input/output contracts and scoring rules.

## Facts
- opportunity_scanner classify converts normalized JSONL items into ranked, scored opportunity leads; --offline uses HeuristicModelClient for deterministic heuristic scoring without model or network.
- CLI flags include --input/-i (required), --output/-o (optional), --config/-c (default config.yaml then config.example.yaml), --threshold (default 40), --offline, --limit N, --now ISO for reproducible recency, --debug for topic_ids and score_breakdown, and --json for a JSON summary.
- Exit codes are 0 when no errors, 1 when some items failed, and 2 for bad arguments/config.
- Input items are one JSON object per line with required url, title, and source; optional text/body/selftext (first present wins), created_utc/created/timestamp as unix seconds for recency, and author preserved in raw.
- Output lead schema has exactly url, title, source, summary, problem, suggested_solution, skills_matched, score, and why; url is always copied from input and assert_no_hallucinated_urls fails if any output URL is not an input URL.
- Scoring max 100: topic match 35 via weighted keyword match against config.topics; intent 30 with problem report 30, question 25, recommendation 20, manual workflow 15, none 0; recency 20 for <=7d, 15 for <=30d, 10 for <=90d, and 5 for older/unknown; sellable 15 high, 9 medium, 4 low, 0 none.
- The model supplies intent, sellable, and semantic fields while numbers are computed deterministically in scoring.py, so ranking is reproducible and explainable; --debug shows the breakdown.
- Prompts are versioned under opportunity_scanner/prompts/<version>/ with classify_system.txt and classify_user.txt (str.format template using {source}, {title}, {url}, {created}, {text}); bump to v2/ and select --prompt-version v2 or LeadClassifier(prompt_version="v2").
- Python API exposes load_config, load_items_jsonl, LeadClassifier, and HermesModelClient; classifier.classify_items(items) returns leads (already sorted by score desc) and model_errors.

## Concepts
- opportunity scanner
- lead scoring
- JSONL
- deterministic heuristic
- prompt versioning
- Python API
- hallucination guard

_Importance: 6 · Confidence: 1_
