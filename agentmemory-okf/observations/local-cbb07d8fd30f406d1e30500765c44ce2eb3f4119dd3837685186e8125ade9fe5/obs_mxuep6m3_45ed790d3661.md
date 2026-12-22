---
type: file_write
title: Guarded checkout module with deny-by-default ordering rules
description: Python implementation of GuardedCheckout with dry-run preview, confirmation tokens, and 17 purchasing guardrails
resource: agentmemory://observation/obs_mxuep6m3_45ed790d3661
tags: ["guarded checkout", "dry-run preview", "confirmation token", "TOCTOU re-verification", "idempotency ledger", "single-flight lock", "Playwright browser automation", "orden de compra protegida", "file_write"]
timestamp: 2026-12-19T12:41:42.075478+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 8
confidence: 1
---
# Summary

A Python module implementing GuardedCheckout was written, encoding seventeen purchasing guardrails from DESIGN.md section 6 into code. The flow uses dry-run preview by default, single-use confirmation tokens, TOCTOU re-verification, idempotency ledger checks, single-flight locking, and confirmation reconciliation before reporting success. It abstracts the browser behind a CheckoutPage protocol for testability with mocked pages and Playwright.

## Facts
- Implemented GuardedCheckout class enforcing DESIGN.md section 6 rules GR-01 through GR-17
- GR-01: dry run by default; GuardedCheckout.preview never submits
- GR-02/03: summary-bound single-use token via ConfirmationAuthority and ConfirmationToken
- GR-04: spend caps from user config re-checked before submission
- GR-05: TOCTOU re-verification re-reads and re-hashes summary before final click; changes abort
- GR-06 address allowlist, GR-16 payment label check enforced
- GR-07 idempotency: ledger refuses repeat summary/order id and keeps in-flight attempts
- GR-08 challenge stop, GR-09 audit before act, GR-10 single-flight lock via RunLock
- GR-17 confirmation reconciliation: success only reported with order id read back from confirmation page
- CheckoutPage protocol defines minimal browser surface: add_to_cart, open_checkout, read_checkout, detect_challenge, click_place_order, read_confirmation
- Preview dataclass holds OrderSummary, summary_hash, and token_ttl_minutes; renders confirmation instruction
- PlacedOrder dataclass records order_id, summary_hash, total, placed_at, and warnings
- Flow is fully testable against mocked pages and reusable with Playwright
- Tool call duration 118ms, status ok, no error

## Concepts
- guarded checkout
- dry-run preview
- confirmation token
- TOCTOU re-verification
- idempotency ledger
- single-flight lock
- Playwright browser automation
- orden de compra protegida

## Files
- `unknown`

_Importance: 8 · Confidence: 1_
