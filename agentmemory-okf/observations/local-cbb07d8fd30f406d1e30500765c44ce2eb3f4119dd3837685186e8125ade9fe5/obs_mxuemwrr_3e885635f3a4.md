---
type: FileRead
title: Checkout HTML normalised parser source
description: Python module returning parsed checkout snapshot data
resource: agentmemory://observation/obs_mxuemwrr_3e885635f3a4
tags: ["HTML parser", "checkout snapshot", "normalised markup", "LayoutError", "FM-09", "amazon-access replay", "fileread"]
timestamp: 2026-12-19T12:39:56.007715+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 5
confidence: 1
---
# Summary

The tool returned Python source code for a normalised checkout HTML parser. It converts stable-id-marked markup into a CheckoutSnapshot, collecting text by element id via HTMLParser. Missing required fields trigger LayoutError (FM-09), and the parser serves both mocked fixtures and the amazon-access replay command while sharing field contracts with the live Playwright adapter.

## Facts
- Module parses normalised checkout HTML into a CheckoutSnapshot dataclass using html.parser.HTMLParser
- Maps 11 stable element IDs to snapshot fields: title, asin, quantity, unit_price, line_subtotal, shipping_speed, shipping_cost, tax, order_total, shipping_address, payment_label
- Missing required fields raise LayoutError (FM-09); the parser never guesses missing values
- Captures element attributes, input names, button ids, and data-challenge markers during parsing
- VOID_TAGS (area, base, br, col, embed, hr, img, input, link, meta, source, track, wbr) are handled specially with value attributes
- Used by mocked checkout fixtures and amazon-access replay on saved HTML; shares field contract with live Playwright adapter
- Confirmation page markers: confirmation-order-id, confirmation-total, confirmation-status

## Concepts
- HTML parser
- checkout snapshot
- normalised markup
- LayoutError
- FM-09
- amazon-access replay

## Files
- `checkout_parser.py`

_Importance: 5 · Confidence: 1_
