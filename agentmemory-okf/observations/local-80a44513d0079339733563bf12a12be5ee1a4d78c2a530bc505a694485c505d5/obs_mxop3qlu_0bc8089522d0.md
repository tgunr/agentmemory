---
type: FileRead
title: Read qa.py script
description: Examining QA automation for gold mapping
resource: agentmemory://observation/obs_mxop3qlu_0bc8089522d0
tags: ["QA automation", "image processing", "luminance metrics", "gold mapping", "fileread"]
timestamp: 2026-12-15T12:46:20.274768+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 4
confidence: 1
---
# Summary

The user is inspecting `qa.py`, which is a quality assurance tool for evaluating gold map generation. It processes image thumbnails, calculates luminance metrics, and generates visual comparison tiles to ensure ground truth is black and coverage is correct.

## Facts
- The script performs visual and numeric QA of gold mappings for 227 thumbnails.
- It categorizes designs into classes: C, D, L, or A based on ID sets.
- Metrics calculated include corner luminance, coverage (lum >= 40), and 50/90th percentile ink luminance.
- Uses `goldmap.render_gold` to generate gold outputs from original RGB images.
- Outputs pair sheets (original vs gold) and per-class metrics.

## Concepts
- QA automation
- image processing
- luminance metrics
- gold mapping

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/deliverables/qa.py`

_Importance: 4 · Confidence: 1_
