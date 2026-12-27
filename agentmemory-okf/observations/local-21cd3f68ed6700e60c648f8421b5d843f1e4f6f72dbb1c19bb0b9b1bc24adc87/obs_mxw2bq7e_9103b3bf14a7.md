---
type: CommandRun
title: Unit test suite fails with 5 test failures
description: python3 -m unittest discover in kanban workspace
resource: agentmemory://observation/obs_mxw2bq7e_9103b3bf14a7
tags: ["Python unit testing", "HTML link extraction", "epoch timestamp conversion", "commandrun"]
timestamp: 2026-12-20T16:30:51.242280+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

The test suite was executed via terminal in the kanban workspace. Five out of 137 tests failed, primarily involving HTML link extraction returning extra links (including sidebar/promo links), failure to parse links from unclosed tags, and a timezone-related epoch timestamp mismatch. These failures indicate the HTML extractor is over-collecting links and the epoch converter mishandles certain timestamp formats.

## Facts
- 137 tests ran, 5 failures, exit code 1, duration 12609 ms
- test_article_links_found_and_absolute: expected 3 URLs, got 4
- test_navigation_and_sidebar_excluded: '/sidebar-promo' unexpectedly found in extracted URLs
- test_unclosed_tags_do_not_raise: expected link https://e.com/x not found
- test_to_epoch_formats: 1733151845.0 != 1733173445.0 (21600 second / 6 hour difference)
- test_html_listing_extracts_article_links: expected 3 items kept, got 4

## Concepts
- Python unit testing
- HTML link extraction
- epoch timestamp conversion

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/tests/test_html_extract.py`
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/tests/test_items.py`
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/tests/test_web.py`

_Importance: 5 · Confidence: 1_
