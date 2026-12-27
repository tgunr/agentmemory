---
type: CommandRun
title: Python HTML parse import failed for Amazon orders
description: Terminal script attempted to parse /tmp/amz_orders_p0.html using amazon-access
resource: agentmemory://observation/obs_my1hnck6_fe32a215eb8c
tags: ["Python import error", "HTML parsing", "amazon_access.htmldom", "Amazon order extraction", "commandrun"]
timestamp: 2026-12-24T11:38:38.550981+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 3
confidence: 1
---
# Summary

The agent tried to inspect Amazon order HTML by locating order-card nodes or data-order-id elements and printing up to ten order summaries. The parse import did not exist in the loaded amazon_access.htmldom module, so no order data was extracted. This indicates the script needs the correct parser function or module API.

## Facts
- Ran a Python heredoc with ~/.venvs/amazon-access/bin/python to read /tmp/amz_orders_p0.html as UTF-8 with errors replaced.
- The script imported parse from amazon_access.htmldom after inserting /Users/davec/.hermes/amazon-access-src/amazon-access/src into sys.path.
- The intended DOM logic selected nodes with class order-card or data-order-id and printed up to ten cards with text length and first 500 characters.
- Execution failed with ImportError: cannot import name 'parse' from 'amazon_access.htmldom' (/Users/davec/.hermes/amazon-access-src/amazon-access/src/amazon_access/htmldom.py).
- Command exited with code 1; the heredoc script was flagged for script execution and auto-approved by an existing always approval.

## Concepts
- Python import error
- HTML parsing
- amazon_access.htmldom
- Amazon order extraction

## Files
- `/tmp/amz_orders_p0.html`
- `/Users/davec/.hermes/amazon-access-src/amazon-access/src/amazon_access/htmldom.py`

_Importance: 3 · Confidence: 1_
