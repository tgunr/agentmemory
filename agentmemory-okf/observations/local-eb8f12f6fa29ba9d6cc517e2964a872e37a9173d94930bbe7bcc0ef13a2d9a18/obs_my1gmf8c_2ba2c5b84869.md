---
type: CommandRun
title: Inspect amazon-access CLI wiring and browser abstraction
description: Grep of cli.py plus top of browser.py in amazon-access source tree
resource: agentmemory://observation/obs_my1gmf8c_2ba2c5b84869
tags: ["Amazon Access CLI", "KeychainSecretStore", "SessionStore", "Playwright adapter", "Python Protocol", "lazy import", "commandrun"]
timestamp: 2026-12-24T11:09:55.740410+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 3
confidence: 1
---
# Summary

The agent inspected the amazon-access package to map its CLI entry points and browser abstraction. Key findings show secrets and sessions split into keychain-backed stores, and browser access isolated behind protocols with a lazy Playwright adapter. This informs how login and session flows are structured and how browser automation can be swapped or mocked.

## Facts
- cli.py exposes main_access(argv) as entry point with subcommands including login (--timeout, default 600 seconds) and orders.
- Secret storage uses KeychainSecretStore; default_session_store() returns SessionStore(KeychainSecretStore(backend)).
- login flow imports interactive_login from .login and calls it with config, store, and timeout_s=args.timeout.
- browser.py defines runtime_checkable Page and BrowserRuntime protocols with url/goto/content/screenshot and page/cookies/close respectively.
- PlaywrightPage wraps a Playwright page with a default 45_000 ms timeout and converts navigation errors into PageLoadError.
- Playwright is imported lazily inside open_playwright_runtime so tests can run against fake pages with no browser installed.

## Concepts
- Amazon Access CLI
- KeychainSecretStore
- SessionStore
- Playwright adapter
- Python Protocol
- lazy import

## Files
- `~/.hermes/amazon-access-src/amazon-access/src/amazon_access/cli.py`
- `~/.hermes/amazon-access-src/amazon-access/src/amazon_access/browser.py`

_Importance: 3 · Confidence: 1_
