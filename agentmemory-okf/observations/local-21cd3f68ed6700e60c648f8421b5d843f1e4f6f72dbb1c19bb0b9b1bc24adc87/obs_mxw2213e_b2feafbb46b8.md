---
type: FileRead
title: WebCollector module source code displayed
description: post_tool_call hook output showing truncated Python collector implementation
resource: agentmemory://observation/obs_mxw2213e_b2feafbb46b8
tags: ["web scraping", "RSS/Atom feed parsing", "HTML content extraction", "canonical URL deduplication", "error-resilient collector pipeline", "fileread"]
timestamp: 2026-12-20T16:23:18.794136+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

The observation displays the source code for a generic web/RSS collector module. It implements a resilient per-source collection pipeline that fetches URLs, parses syndication feeds or extracts HTML content, normalizes candidates to Item objects, applies include/exclude keyword filters, deduplicates by canonical URL, caps results per source, and records state—all while isolating errors so one bad source does not fail the entire batch.

## Facts
- WebCollector.collect(source, config) handles one configured web source through fetch, parse/extract, normalize, filter, dedupe, cap, and record steps
- Feed types supported: RSS, Atom, RDF; falls back to HTML link/text extraction for non-feeds or malformed feeds
- Items are normalized to the shared Item contract and deduplicated by canonical URL both in-batch and against persistent state
- SourceReport dataclass tracks source_id, url, kind, status (ok|partial|error), http_status, item counts (found/filtered/duplicate/kept), errors, warnings, and duration
- CollectResult aggregates items and per-source reports, with a failed_sources property and to_dict serialization
- MAX_TEXT_CHARS = 4000 clips body text to prevent bloat in reports/state
- Individual source failures (timeouts, non-200s, parser errors) are captured in that source's report without raising or stopping other sources

## Concepts
- web scraping
- RSS/Atom feed parsing
- HTML content extraction
- canonical URL deduplication
- error-resilient collector pipeline

_Importance: 5 · Confidence: 1_
