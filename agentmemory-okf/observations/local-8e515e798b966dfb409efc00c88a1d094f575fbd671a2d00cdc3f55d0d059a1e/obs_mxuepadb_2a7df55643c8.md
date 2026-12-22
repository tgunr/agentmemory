---
type: FileRead
title: Read-only navigation wrapper with URL allowlisting and mutation guards
description: Python source implementing read-only constraints for Amazon order lookup navigation
resource: agentmemory://observation/obs_mxuepadb_2a7df55643c8
tags: ["read-only navigation wrapper", "URL allowlisting", "Amazon order pages", "navigation guardrails", "fileread"]
timestamp: 2026-12-19T12:41:46.943624+00:00
source: agentmemory
session_id: local-8e515e798b966dfb409efc00c88a1d094f575fbd671a2d00cdc3f55d0d059a1e
importance: 7
confidence: 1
---
# Summary

Read source code for a read-only navigation wrapper designed to prevent accidental state-changing actions during Amazon order lookup. The module classifies URLs as allowed/mutating/foreign using path prefixes, mutating path markers, and mutating query keys, while the ReadOnlyPage class restricts exposed browser methods and enforces a page budget with pacing delays.

## Facts
- Wrapper exposes only goto, content, screenshot, and url methods; deliberately no click or form-submit
- ALLOWED_PATH_PREFIXES defines 9 permitted GET path prefixes covering order history, order details, and ship tracking
- MUTATING_PATH_MARKERS lists 13 path fragments indicating state-changing endpoints (cart, checkout, buy, cancel, return-item, etc.)
- MUTATING_QUERY_KEYS lists 12 query keys treated as actions rather than filters (cancel, return, buy, add, place, payment, address, subscribe, delete, modify, purchase, checkout)
- classify_url returns UrlVerdict with kind allowed/mutating/foreign by checking host region, mutating path markers, mutating query keys, then allowed prefixes
- ReadOnlyPage enforces per-run max_pages budget (default 30), human pacing delay (default 2.0s), and injectable sleep/rng for tests
- Exceptions NavigationBudgetExceeded and ReadOnlyViolation are imported from .errors

## Concepts
- read-only navigation wrapper
- URL allowlisting
- Amazon order pages
- navigation guardrails

_Importance: 7 · Confidence: 1_
