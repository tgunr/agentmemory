---
type: CommandRun
title: Test article scoring logic for URL and text
description: Validating opportunity_scanner.html_extract scoring against sample blog URL
resource: agentmemory://observation/obs_mxw2d62k_7d05f661b6d0
tags: ["opportunity_scanner", "article scoring", "URL path regex", "content classification", "commandrun"]
timestamp: 2026-12-20T16:31:58.460746+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 4
confidence: 1
---
# Summary

A terminal command executed a Python validation script to test the article detection scoring logic in opportunity_scanner.html_extract. The script evaluated a sample blog URL and promotional text, producing a total score of 4.0, confirming each scoring component (text length, path regex match, path depth, path length, hostname) contributes as expected.

## Facts
- Terminal command ran in /home/davec/.hermes/kanban/workspaces/t_a432cdc0
- Python snippet imported _ARTICLE_PATH_RE, _BORING_PATH_RE, _BINARY_SUFFIX_RE from opportunity_scanner.html_extract
- URL https://shop.example/blog/2024/09/sidebar-promo/ produced total score 4.0
- Text 'Buy our laser filament' is 22 characters, contributing +1.0 to score
- Scoring components: text length (+1.0), article path regex (+1.5), path depth >=2 (+0.5), path length >=20 (+0.5), hostname shop.example match (+0.5)
- Exit code 0, no error, status ok

## Concepts
- opportunity_scanner
- article scoring
- URL path regex
- content classification

## Files
- `opportunity_scanner/html_extract.py`

_Importance: 4 · Confidence: 1_
