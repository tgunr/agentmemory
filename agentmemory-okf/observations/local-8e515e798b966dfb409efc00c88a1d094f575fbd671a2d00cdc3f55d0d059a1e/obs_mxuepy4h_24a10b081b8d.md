---
type: file_write
title: Browser boundary module with Playwright adapter
description: Python source defining Page/BrowserRuntime protocols and Playwright implementation
resource: agentmemory://observation/obs_mxuepy4h_24a10b081b8d
tags: ["Browser abstraction layer", "Python Protocol runtime_checkable", "Playwright adapter", "Lazy import", "Contextmanager factory", "Test doubles / fake pages", "file_write"]
timestamp: 2026-12-19T12:42:17.729904+00:00
source: agentmemory
session_id: local-8e515e798b966dfb409efc00c88a1d094f575fbd671a2d00cdc3f55d0d059a1e
importance: 6
confidence: 1
---
# Summary

A browser boundary module was written that abstracts browser interactions behind Python protocols (Page, BrowserRuntime) with a concrete Playwright adapter. The architecture uses lazy imports and a contextmanager runtime factory so the test suite can run against fake pages without a browser installed, while keeping the door open to swap Playwright for Selenium or CDP without affecting parsers.

## Facts
- Defines runtime_checkable Page protocol with url, goto, content, screenshot members
- Defines runtime_checkable BrowserRuntime protocol with page, cookies, close members
- PlaywrightPage adapts Playwright Page to Page protocol with 45_000 ms default timeout and PageLoadError wrapping
- PlaywrightRuntime dataclass wraps Playwright page and browser context, exposing cookies() and close()
- cookie_for_playwright maps stored cookie dicts to Playwright add_cookies shape including sameSite and expires handling
- open_playwright_runtime is a contextmanager factory that lazily imports sync_playwright, launches Chromium, injects cookies, yields BrowserRuntime, and closes on exit
- No persistent browser profile is used; keychain is the only durable session state per DESIGN.md T1
- Playwright import is lazy inside open_playwright_runtime; raises PageLoadError with install instructions if Playwright is missing
- Design intent is to swap Playwright for Selenium/CDP without touching parsers, and to run tests against fake pages with no browser installed

## Concepts
- Browser abstraction layer
- Python Protocol runtime_checkable
- Playwright adapter
- Lazy import
- Contextmanager factory
- Test doubles / fake pages

_Importance: 6 · Confidence: 1_
