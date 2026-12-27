---
type: CommandRun
title: Inspected opportunity_scanner classifier and scoring modules
description: Ran sed/grep in /home/davec/.hermes/kanban/workspaces/t_8742a3cd/base to view classifier.py, scoring.py, and fetch.py
resource: agentmemory://observation/obs_mxw2s2xb_fbbf56c8c170
tags: ["opportunity scanner", "item normalization dataclass", "recency points scoring", "classifier.py", "scoring.py", "commandrun"]
timestamp: 2026-12-20T16:43:34.223357+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the opportunity_scanner package to understand its item normalization, classification, and scoring logic. The output revealed the Item dataclass with flexible field mapping and the recency_points scoring function. This matters for understanding how items are classified and scored in the system.

## Facts
- Task ID: 67259add-11f7-4dcd-8262-6165450b096f
- Command read opportunity_scanner/classifier.py lines 34-90, showing ItemError, _format_created, Item dataclass, and Classification dataclass
- Command grepped opportunity_scanner/scoring.py for recency_points (lines 168-183) and score_item (line 186+)
- Item dataclass fields: url, title, source, text, created_utc, author, raw; from_mapping accepts text/body/selftext and created_utc/created/timestamp
- recency_points returns points by item age using RECENCY_BUCKETS; missing/unparseable dates get the neutral bucket
- grep for class Fetcher in fetch.py was included but output truncated before showing results

## Concepts
- opportunity scanner
- item normalization dataclass
- recency points scoring
- classifier.py
- scoring.py

## Files
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/opportunity_scanner/classifier.py`
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/opportunity_scanner/scoring.py`
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/opportunity_scanner/fetch.py`

_Importance: 3 · Confidence: 1_
