---
type: CommandRun
title: Unittest run failed with 3 HTML extraction assertion failures
description: Ran 137 tests in workspace t_a432cdc0; exit code 1
resource: agentmemory://observation/obs_mxw2cm2x_dca7502f8c9b
tags: ["Python unittest", "HTML link extraction", "sidebar exclusion", "listing page parsing", "URL filtering", "commandrun"]
timestamp: 2026-12-20T16:31:32.553008+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

The unittest suite ran 137 tests but failed 3 assertions around HTML listing extraction. All failures involve an extra item or URL, specifically sidebar-promo being included in an otherwise expected set of 3 articles. This points to listing-page filtering or sidebar exclusion logic not removing promo links.

## Facts
- Ran unittest discovery from /home/davec/.hermes/kanban/workspaces/t_a432cdc0 against the tests directory
- Test run completed in 12.023s with 137 tests, exit code 1, and 3 failures
- tests/test_html_extract.py::ListingPageTests::test_article_links_found_and_absolute expected len(urls) == 3 but received 4
- tests/test_html_extract.py::ListingPageTests::test_navigation_and_sidebar_excluded found /sidebar-promo unexpectedly; returned URLs included shop.example/blog/2024/09/sidebar-promo/ alongside three other article URLs
- tests/test_web.py::HtmlCollectTests::test_html_listing_extracts_article_links expected report.items_kept == 3 but received 4

## Concepts
- Python unittest
- HTML link extraction
- sidebar exclusion
- listing page parsing
- URL filtering

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/tests/test_html_extract.py`
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/tests/test_web.py`

_Importance: 5 · Confidence: 1_
