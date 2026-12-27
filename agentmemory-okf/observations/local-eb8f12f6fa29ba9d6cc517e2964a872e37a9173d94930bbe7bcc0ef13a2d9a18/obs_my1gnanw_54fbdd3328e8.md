---
type: CommandRun
title: Inspect browser.py cookie handling and Chrome cookies SQLite schema
description: Reading browser.py lines 80-220 and probing Chrome's Cookies database meta/cookies tables
resource: agentmemory://observation/obs_my1gnanw_54fbdd3328e8
tags: ["Playwright cookies", "Chrome cookies SQLite schema", "encrypted_value BLOB", "keychain-backed sessions", "DESIGN.md T1", "contextmanager", "commandrun"]
timestamp: 2026-12-24T11:10:36.476758+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 5
confidence: 1
---
# Summary

The agent inspected browser.py to confirm how stored cookies are mapped and injected into a Playwright session, and separately queried the local Chrome Cookies SQLite database to verify its meta values and schema. This matters because encrypted_value is stored as a BLOB and the app relies on the keychain rather than a persistent browser profile.

## Facts
- browser.py defines cookie_for_playwright, mapping stored cookies to Playwright add_cookies shape: name, value, domain, path defaulting to "/", httpOnly, secure, optional expires converted to float, and sameSite only when it is Strict, Lax, or None.
- open_playwright_runtime is a contextmanager that launches headless Chromium via Playwright sync API, creates a context with record.meta.user_agent, injects cookies, yields PlaywrightRuntime, and closes context and browser; it uses no persistent profile because the keychain is the only durable session state (DESIGN.md T1).
- Chrome Cookies meta table contains mmap_status=-1, version=24, and last_compatible_version=24.
- The cookies table has 20 columns including creation_utc, host_key, top_frame_site_key, name, value, encrypted_value (BLOB), path, expires_utc, is_secure, is_httponly, last_access_utc, has_expires, is_persistent, priority, samesite, source_scheme, source_port, last_update_utc, source_type, and has_cross_site_ancestor.
- The terminal command exited with code 0 and took 326 ms.

## Concepts
- Playwright cookies
- Chrome cookies SQLite schema
- encrypted_value BLOB
- keychain-backed sessions
- DESIGN.md T1
- contextmanager

## Files
- `~/.hermes/amazon-access-src/amazon-access/src/amazon_access/browser.py`
- `~/Library/Application Support/Google/Chrome/Default/Cookies`

_Importance: 5 · Confidence: 1_
