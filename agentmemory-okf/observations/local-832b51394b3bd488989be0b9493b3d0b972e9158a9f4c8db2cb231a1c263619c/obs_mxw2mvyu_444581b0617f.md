---
type: task
title: Opportunity Scanner Classifier 0.2.0 built and packaged
description: Task a6e7c928 completed successfully with distribution tarball
resource: agentmemory://observation/obs_mxw2mvyu_444581b0617f
tags: ["lead classification", "opportunity scanner", "hallucination guard", "free model client", "JSONL pipeline", "task"]
timestamp: 2026-12-20T16:39:31.926469+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 8
confidence: 1
---
# Summary

The opportunity-scanner-classifier 0.2.0 task completed successfully. The package classifies Reddit-style items into ranked leads using a free Hermes model or an offline heuristic, with 101 tests passing and a verified end-to-end run on sample input. A distribution tarball was produced for reuse.

## Facts
- Artifact produced: /home/davec/.hermes/kanban/workspaces/t_2f9f127b/dist/opportunity-scanner-classifier-0.2.0.tar.gz
- 12 sample input items classified into 7 ranked leads (scores 84,80,80,71,59,56,54); 5 negatives (show-off, meme, for-sale, unrelated pizza, keyword-in-passing dog) skipped
- No hallucinated URLs: Lead.url always copied from input item; assert_no_hallucinated_urls raises on any non-input URL
- Fresh tarball extract runs: `python -m opportunity_scanner classify --input fixtures/sample_input.jsonl --offline` -> "12 items -> 7 leads, 0 errors", exit 0; 101 tests OK
- HermesModelClient uses free model via `hermes chat --oneshot --provider kilocode -m kilo-auto/free`; live-verified on 2 fixture items
- Model clients: HermesModelClient (free), HeuristicModelClient (offline deterministic), StubModelClient (tests)
- Changed files include classifier, scoring, pipeline, model_client, prompts, cli, tests, fixtures, docs, README, pyproject, and dist tarball
- Output schema: url, title, source, summary, problem, suggested_solution, skills_matched, score, why
- CLI: python -m opportunity_scanner classify --input ITEMS.jsonl [--output LEADS.jsonl] [--config CFG] [--threshold 40] [--offline | --limit N] [--prompt-version v1] [--now ISO] [--debug] [--json]

## Concepts
- lead classification
- opportunity scanner
- hallucination guard
- free model client
- JSONL pipeline

## Files
- `/home/davec/.hermes/kanban/workspaces/t_2f9f127b/dist/opportunity-scanner-classifier-0.2.0.tar.gz`

_Importance: 8 · Confidence: 1_
