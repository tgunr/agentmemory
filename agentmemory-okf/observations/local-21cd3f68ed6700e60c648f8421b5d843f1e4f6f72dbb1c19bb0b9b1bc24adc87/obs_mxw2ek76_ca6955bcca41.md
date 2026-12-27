---
type: FileRead
title: Collectors and item contract documentation
description: opportunity_scanner collector architecture and Item schema
resource: agentmemory://observation/obs_mxw2ek76_ca6955bcca41
tags: ["item contract", "canonical URL", "web collector", "RSS/Atom feed parsing", "HTML extraction", "deduplication", "SourceReport", "fileread"]
timestamp: 2026-12-20T16:33:03.426430+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 3
confidence: 1
---
# Summary

Read documentation describing the opportunity_scanner collector architecture, the Item contract, URL canonicalization rules, the Web/RSS collection pipeline, and failure-isolation via SourceReport. The doc covers fetch, feed detection/parsing, HTML extraction, normalization, filtering, dedupe/capping, and state persistence.

## Facts
- Item contract defined in opportunity_scanner.items.Item with keys: source_id, source_type, url, canonical_url, title, text, author, created_utc, fetched_at, extra
- Items persisted as JSONL via append_items/read_items; unparsable lines skipped
- canonicalize_url resolves relative links, keeps http(s), lowercases scheme/host, drops default ports and fragment, drops tracking params (utm_*, fbclid, gclid, mc_cid, ...), sorts query, collapses slashes, drops trailing slash
- WebCollector.collect returns (items, SourceReport)
- Collection pipeline: fetch -> detect feed -> parse feed -> extract HTML -> normalize -> filter -> dedupe/cap -> persist state
- Fetcher: per-request timeout, bounded retries for timeouts/429/5xx, gzip/deflate, 8MB body cap, min delay per host
- Feed detection: explicit RSS/Atom/XML content type or document starts with rss/feed/rdf:RDF
- Feed parsing supports RSS 2.0, RSS 1.0/RDF, Atom; repairs illegal XML chars, bare ampersands, HTML entities; dates normalize to epoch seconds; unparseable feeds fall back to HTML extraction
- HTML extraction uses html.parser walk ignoring nav/footer/aside/forms/scripts, tracks main-content ancestry and heading context, scores links, penalizes menus/sidebars/pagination/read-more; single article page becomes one item
- Filtering uses include/exclude keywords case-insensitive word-aware against title+text, exclusion wins
- Dedupe by canonical URL against state, cap at effective_max_items (per-source max_items never above global max_items_per_source)
- State persisted (seen URLs + per-source run history) unless --dry-run
- Every source produces a SourceReport with kind, status, http_status, items_found/kept/filtered/duplicate/capped

## Concepts
- item contract
- canonical URL
- web collector
- RSS/Atom feed parsing
- HTML extraction
- deduplication
- SourceReport

_Importance: 3 · Confidence: 1_
