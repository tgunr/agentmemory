---
type: CommandRun
title: Playwright session test on Amazon orders page redirected to Sign-In
description: Headless Chromium loaded stored Amazon cookies but landed on amazon.com/ap/signin, 0 order cards found
resource: agentmemory://observation/obs_my1hmofz_323f1f45c191
tags: ["Playwright sync API", "cookie injection into browser context", "Amazon session authentication / sign-in redirect", "macOS Keychain secret storage (KeychainSecretStore, MacKeychainBackend)", "headless Chromium", "order history scraping", "commandrun"]
timestamp: 2026-12-24T11:38:07.295815+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 6
confidence: 1
---
# Summary

The agent attempted to verify that stored Amazon session cookies still work by replaying them in a headless browser against the 2023 orders page. Instead of the orders list, Amazon redirected to its sign-in flow, indicating the session cookies are stale, incomplete, or insufficient for this endpoint. This matters because any scraping of order history will need a refreshed login or a different auth strategy.

## Facts
- Script ran with ~/.venvs/amazon-access/bin/python and inserted /Users/davec/.hermes/amazon-access-src/amazon-access/src into sys.path.
- Loaded cookies via KeychainSecretStore(MacKeychainBackend()) using SecretName.SESSION_COOKIES, and metadata via SecretName.SESSION_META; user agent taken from meta['user_agent'].
- Cookie conversion mapped name, value, domain, path (default "/"), httpOnly, secure, optional expires (only when not None/0/-1), and sameSite when Strict/Lax/None.
- Launched headless Chromium with the stored user agent and locale "en-US", added cookies, then navigated to https://www.amazon.com/your-orders/orders?timeFilter=year-2023&page=0 with wait_until="domcontentloaded" and 60000ms timeout, plus a 3000ms wait.
- Result page title was "Amazon Sign-In" and URL was amazon.com/ap/signin with openid.pape.max_auth_age=0, openid.return_to pointing to the orders URL, openid.assoc_handle=amzn_retail_yourorders_us, and __rxc=AMZAFK8LWJOOW6T+Hy/IqMnPq1V8w.
- Selector count for '.order-card, [data-order-id]' was 0; exit code 0 and status ok, so the failure is an authentication redirect rather than a crash.
- Command was flagged as heredoc script execution and auto-approved under an earlier 'always' approval rule.

## Concepts
- Playwright sync API
- cookie injection into browser context
- Amazon session authentication / sign-in redirect
- macOS Keychain secret storage (KeychainSecretStore, MacKeychainBackend)
- headless Chromium
- order history scraping

## Files
- `/Users/davec/.hermes/amazon-access-src/amazon-access/src`

_Importance: 6 · Confidence: 1_
