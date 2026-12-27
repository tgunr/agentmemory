---
type: FileRead
title: Read read-only URL wrapper in amazon-access readonly.py
description: Inspecting the read-only navigation guardrail implementation in the amazon-access project
resource: agentmemory://observation/obs_my1gpu03_c781df1fdefe
tags: ["read-only navigation wrapper", "URL allowlist validation", "DESIGN.md GR-11/GR-12 guardrails", "Amazon order pages and tracking", "Python dataclass", "urllib.parse URL parsing", "fileread"]
timestamp: 2026-12-24T11:12:34.851459+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 2
confidence: 1
---
# Summary

The agent read the beginning of readonly.py, the read-only navigation guardrail for the amazon-access project. The classifier enforces DESIGN.md GR-11/GR-12 by allowing only read-only order/tracking pages and rejecting any state-changing path or query, while relying on a per-run page budget and human pacing. This defines the safety boundary for automated order lookup and the remainder of the file was not yet read.

## Facts
- The file read was ~/.hermes/amazon-access-src/amazon-access/src/amazon_access/readonly.py, the first 140 lines of a longer module.
- The module is a read-only navigation wrapper (DESIGN.md GR-11/GR-12) exposing only goto/content/screenshot/url with no click or form-submit, so actions like Buy again, Add to cart, and Cancel order cannot be triggered from lookup code.
- ALLOWED_PATH_PREFIXES permits only order-history, order-details, ship-track, progress-tracker, and tracking page prefixes such as /gp/css/order-history, /gp/order-details, /your-orders/orders, and /progress-tracker.
- MUTATING_PATH_MARKERS block paths containing /cart, /checkout, /buy, /address, /payment, /subscription, /wishlist, /review, /hz/wishlist, add-to-cart, buy-now, place-order, cancel, and return-item.
- MUTATING_QUERY_KEYS block query keys including cancel, return, buy, add, place, payment, address, subscribe, delete, modify, purchase, and checkout.
- UrlVerdict is a frozen dataclass with kind (allowed, mutating, or foreign) and a reason string, plus an allowed property.
- classify_url(url, region="amazon.com") checks http(s) scheme, host equality or subdomain of the region, mutating path and query markers, then allows only paths starting with ALLOWED_PATH_PREFIXES, otherwise returning foreign with a reason.

## Concepts
- read-only navigation wrapper
- URL allowlist validation
- DESIGN.md GR-11/GR-12 guardrails
- Amazon order pages and tracking
- Python dataclass
- urllib.parse URL parsing

## Files
- `~/.hermes/amazon-access-src/amazon-access/src/amazon_access/readonly.py`

_Importance: 2 · Confidence: 1_
