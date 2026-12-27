---
type: FileRead
title: Playwright checkout adapter source read
description: Python module for Amazon checkout automation with centralized selectors
resource: agentmemory://observation/obs_mxueqf4c_67f2e674a27b
tags: ["Playwright automation", "checkout automation", "selector drift", "LayoutError", "fileread"]
timestamp: 2026-12-19T12:42:39.756899+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 5
confidence: 1
---
# Summary

A Python source file was read, revealing the PlaywrightCheckoutPage implementation for Amazon checkout automation. The module centralizes all Amazon DOM selectors in one dict and uses helper methods that raise LayoutError with screenshot paths instead of guessing when selectors drift. Challenge selectors for captcha, OTP, and signin are explicitly marked as requiring human intervention.

## Facts
- Module is a live Playwright adapter for amazon_access.checkout.CheckoutPage
- Imports Playwright lazily so the rest of the package runs without it
- SELECTORS dict centralizes Amazon DOM hooks for add_to_cart, checkout fields, totals, and confirmation
- CHALLENGE_SELECTORS defines captcha, otp, and signin markers requiring human takeover
- PlaywrightCheckoutPage class wraps a Playwright Page with _text/_attr helpers raising LayoutError on selector drift
- Output was truncated mid-way through the _attr method definition

## Concepts
- Playwright automation
- checkout automation
- selector drift
- LayoutError

_Importance: 5 · Confidence: 1_
