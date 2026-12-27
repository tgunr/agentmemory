---
type: FileRead
title: Viewed personal-finance-csv-analysis skill
description: Skill for turning bank CSV exports into clean datasets, summaries, charts, and refresh workflow
resource: agentmemory://observation/obs_mtbnotpa_4ec9c3a65d66
tags: ["personal finance CSV analysis", "bank CSV normalization", "monthly refresh workflow", "padded markdown tables", "fileread"]
timestamp: 2026-08-27T15:06:55.195617+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 2
confidence: 1
---
# Summary

The personal-finance-csv-analysis skill was loaded. It prescribes an end-to-end pipeline for bank/credit card CSV exports: project scaffolding, normalization, analysis with charts, AI-assisted categorization, padded markdown reports, and a single refresh.py entrypoint. It also documents common pitfalls around remote paths, inconsistent amount signs, and pending transactions.

## Facts
- Skill path: /Users/davec/.hermes/profiles/personal/skills/data-science/personal-finance-csv-analysis/SKILL.md
- Workflow: scaffold raw/processed/analysis/exports dirs, normalize schema via process.py, summarize/chart via analyze.py, suggest categories via ai_categorize.py, write padded markdown reports, provide refresh.py entrypoint
- Pitfalls: bank UIs change often (prefer CSV); verify files via shell before assuming missing; some paths are remote; handle missing matplotlib gracefully; classify flow by amount sign; separate pending vs posted transactions
- Support files: scripts/markdown_table.py, templates/refresh.py, references/usaa-session-notes.md
- Markdown tables must be padded/right-aligned using a helper computing column widths

## Concepts
- personal finance CSV analysis
- bank CSV normalization
- monthly refresh workflow
- padded markdown tables

## Files
- `/Users/davec/.hermes/profiles/personal/skills/data-science/personal-finance-csv-analysis/SKILL.md`

_Importance: 2 · Confidence: 1_
