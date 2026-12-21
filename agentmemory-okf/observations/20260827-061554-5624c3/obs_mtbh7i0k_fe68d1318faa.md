---
type: FileRead
title: Viewed personal-finance-csv-analysis skill documentation
description: skill_view retrieved the SKILL.md for bank CSV export analysis
resource: agentmemory://observation/obs_mtbh7i0k_fe68d1318faa
tags: ["personal finance CSV analysis", "bank transaction data pipeline", "monthly refresh workflow", "markdown tables", "fileread"]
timestamp: 2026-08-27T12:05:29.195174+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 3
confidence: 1
---
# Summary

The user viewed the personal-finance-csv-analysis skill documentation, which provides an end-to-end workflow for turning raw bank/credit card CSV exports into clean datasets, summaries, charts, and a reusable monthly refresh pipeline. The skill details project scaffolding, schema normalization, AI categorization, padded markdown table generation, and pitfalls around file encoding, remote paths, matplotlib availability, amount sign handling, and pending vs posted transactions. This read establishes context for any future finance analysis project scaffolding.

## Facts
- Skill name: personal-finance-csv-analysis
- Description: Analyze bank CSV exports into clean reports and pipelines
- Path: data-science/personal-finance-csv-analysis/SKILL.md
- Skill directory: /Users/davec/.hermes/profiles/personal/skills/data-science/personal-finance-csv-analysis
- Readiness status: available; no setup needed
- Linked files: references/usaa-session-notes.md, templates/refresh.py, scripts/markdown_table.py
- Workflow covers scaffolding raw/processed/analysis/exports/, process.py, analyze.py, ai_categorize.py, markdown reports, refresh.py
- Pitfalls include CSV over OFX/QFX, verifying remote paths, missing matplotlib, inconsistent amount signs, separating pending from posted
- No required environment variables or commands

## Concepts
- personal finance CSV analysis
- bank transaction data pipeline
- monthly refresh workflow
- markdown tables

## Files
- `data-science/personal-finance-csv-analysis/SKILL.md`

_Importance: 3 · Confidence: 1_
