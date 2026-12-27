---
type: task
title: Web collector 0.2.0 deliverable completed
description: Packaged opportunity-scanner-web-collector tarball with acceptance criteria and reusable interfaces documented
resource: agentmemory://observation/obs_mxw2ibcm_42cd114388b7
tags: ["web collector", "canonical URL deduplication", "StateStore", "failure isolation", "dry run", "CLI packaging", "task"]
timestamp: 2026-12-20T16:35:58.582412+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 8
confidence: 1
---
# Summary

The web collector task completed successfully and produced a version 0.2.0 source tarball. It includes implementation, tests, fixtures, documentation, and packaging changes, with documented acceptance behavior for deduplication, per-source failure isolation, and dry-run reporting.

## Facts
- Artifact created at /home/davec/.hermes/kanban/workspaces/t_a432cdc0/dist/opportunity-scanner-web-collector-0.2.0.tar.gz
- Deliverable attachment path after completion: /home/davec/.hermes/kanban/attachments/t_a432cdc0/opportunity-scanner-web-collector-0.2.0.tar.gz
- Canonical URL deduplication is in-batch, global across sources, and across runs via StateStore; a second source reports 3 duplicates and a second run reports 3 duplicate RSS plus 1 duplicate HTML with 0 kept
- Failure isolation keeps unreachable sources reported as errors while other sources still return items; tests cover 404, timeout, malformed, and crashing-fetcher cases per source
- Live dry-run output: hnrss.org/frontpage reports rss 20 found, 3 kept (max_items 3), 15 filtered; example.com reports html 1 kept via page-as-article fallback; 127.0.0.1:9 reports connection refused; exit code 0; no state or items written
- CLI entrypoints: python -m opportunity_scanner collect --config CFG [--source ID] [--dry-run] [--state PATH] [--items-out PATH] [--json] [--timeout S] [--no-delay] [--list-sources] and console script opportunity-collect
- Exit codes: 0 when at least one source succeeds, 1 when every source fails, 2 for bad config or arguments
- Item contract keys: source_id, source_type, url, canonical_url, title, text, author, created_utc, fetched_at, extra
- Reusable components include items, fetch, feeds, html_extract, filters, state, web, and CLI modules plus SourceReport serialization
- Tarball preserves package layout including the parent config layer

## Concepts
- web collector
- canonical URL deduplication
- StateStore
- failure isolation
- dry run
- CLI packaging

## Files
- `opportunity_scanner/items.py`
- `opportunity_scanner/fetch.py`
- `opportunity_scanner/feeds.py`
- `opportunity_scanner/html_extract.py`
- `opportunity_scanner/filters.py`
- `opportunity_scanner/state.py`
- `opportunity_scanner/web.py`
- `opportunity_scanner/cli.py`
- `opportunity_scanner/__init__.py`
- `opportunity_scanner/__main__.py`
- `tests/support.py`
- `tests/fixtures/rss.xml`
- `tests/fixtures/atom.xml`
- `tests/fixtures/malformed.xml`
- `tests/fixtures/page.html`
- `tests/fixtures/article.html`
- `tests/fixtures/notfound.html`
- `tests/test_items.py`
- `tests/test_feeds.py`
- `tests/test_html_extract.py`
- `tests/test_filters.py`
- `tests/test_state.py`
- `tests/test_web.py`
- `tests/test_cli.py`
- `docs/COLLECTORS.md`
- `README.md`
- `pyproject.toml`
- `dist/opportunity-scanner-web-collector-0.2.0.tar.gz`
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/dist/opportunity-scanner-web-collector-0.2.0.tar.gz`
- `/home/davec/.hermes/kanban/attachments/t_a432cdc0/opportunity-scanner-web-collector-0.2.0.tar.gz`

_Importance: 8 · Confidence: 1_
