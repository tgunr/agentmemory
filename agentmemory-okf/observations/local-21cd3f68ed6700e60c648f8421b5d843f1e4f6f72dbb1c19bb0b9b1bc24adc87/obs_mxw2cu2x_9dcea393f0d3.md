---
type: CommandRun
title: HTML link extraction test on fixture page
description: Validated html_extract link scoring on tests/fixtures/page.html
resource: agentmemory://observation/obs_mxw2cu2x_9dcea393f0d3
tags: ["HTML extraction", "link scoring", "boilerplate detection", "main content detection", "commandrun"]
timestamp: 2026-12-20T16:31:42.921033+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 4
confidence: 1
---
# Summary

Ran the opportunity_scanner HTML extractor against a fixture page to verify link classification. Main-content blog posts scored highly and were marked in_main, while navigation, footer, sidebar promo, and privacy links were correctly flagged as boilerplate with negative/low scores.

## Facts
- Command ran extract_html on tests/fixtures/page.html with base_url https://shop.example/notes
- Three main-content blog links scored 7.0-8.0 with in_main=True and boilerplate=False
- Seven boilerplate links (nav, tags, footer, sidebar promo, privacy) scored -7.5 to 2.0 with in_main=False and boilerplate=True
- Exit code 0, no errors

## Concepts
- HTML extraction
- link scoring
- boilerplate detection
- main content detection

## Files
- `opportunity_scanner/html_extract.py`
- `tests/fixtures/page.html`

_Importance: 4 · Confidence: 1_
