---
type: Search
title: Viewed personal-finance-csv-analysis skill definition
description: skill_view returned full SKILL.md content for personal finance CSV analysis workflow
resource: agentmemory://observation/obs_mtcn6mrq_fbf5b8fce5ac
tags: ["personal finance CSV analysis", "bank CSV export processing", "transaction categorization", "cash flow analysis", "refresh workflow", "search"]
timestamp: 2026-08-28T07:40:32.571268+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 3
confidence: 1
---
# Summary

The agent invoked skill_view to retrieve the full definition of the personal-finance-csv-analysis skill. The skill provides an end-to-end workflow for normalizing bank/credit card CSV exports, generating summaries and charts, AI-categorizing uncategorized transactions, and running a monthly refresh pipeline. No setup is required and the skill is immediately available for use.

## Facts
- Skill name: personal-finance-csv-analysis
- Description: Analyze bank CSV exports into clean reports and pipelines
- Path: data-science/personal-finance-csv-analysis/SKILL.md
- Skill directory: /Users/davec/.hermes/profiles/personal/skills/data-science/personal-finance-csv-analysis
- Readiness status: available; setup_needed: false; no missing requirements or credentials
- Workflow scaffolds raw/, processed/, analysis/, exports/ folders then builds process.py, analyze.py, ai_categorize.py, markdown reports, and refresh.py
- Support files: scripts/markdown_table.py, templates/refresh.py, references/usaa-session-notes.md
- Key pitfalls include inconsistent amount signs, pending vs posted separation, missing matplotlib handling, and remote path verification

## Concepts
- personal finance CSV analysis
- bank CSV export processing
- transaction categorization
- cash flow analysis
- refresh workflow

## Files
- `data-science/personal-finance-csv-analysis/SKILL.md`
- `/Users/davec/.hermes/profiles/personal/skills/data-science/personal-finance-csv-analysis/SKILL.md`

_Importance: 3 · Confidence: 1_
