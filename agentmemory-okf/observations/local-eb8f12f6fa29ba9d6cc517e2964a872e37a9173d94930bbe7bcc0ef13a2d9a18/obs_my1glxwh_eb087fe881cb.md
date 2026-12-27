---
type: CommandRun
title: Inspected Chrome Amazon cookies and Playwright browser caches
description: Terminal Python script queried the Chrome Cookies SQLite database and listed Playwright ms-playwright cache
resource: agentmemory://observation/obs_my1glxwh_eb087fe881cb
tags: ["Chrome Cookies SQLite database", "cookie metadata inspection", "Playwright chromium caches", "macOS Keychain encryption", "commandrun"]
timestamp: 2026-12-24T11:09:33.281029+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 2
confidence: 1
---
# Summary

The agent inspected Amazon cookies stored in the local Chrome profile to understand session state and browser automation context. It confirmed that cookie values are encrypted rather than plaintext and that Playwright Chromium builds are cached locally. This matters for deciding whether automation should reuse the existing browser profile or use separate Playwright sessions.

## Facts
- Read a copy of ~/Library/Application Support/Google/Chrome/Default/Cookies via sqlite3 and selected rows where host_key contains amazon.
- Found 14 Amazon cookie rows across .amazon.com and www.amazon.com, including at-main, i18n-prefs, lc-main, rx, sess-at-main, session-id, session-id-time, sso-state-main, sst-main, ubid-main, session-token, __Secure-id_dbp, csm-hit, and x-main.
- All plaintext value lengths were 0, while encrypted_value lengths ranged from 51 to 483 bytes; many share encrypted prefix 7631300498BDE965.
- Cookies are marked Secure and mostly HttpOnly, with path / and expirations ranging from 2026-12-24 to 2028-01-25.
- Playwright cache at ~/Library/Caches/ms-playwright contains chromium_headless_shell-1260, chromium-1260, and ffmpeg-1013.
- Command exited 0 and was auto-approved under an earlier always approval for heredoc script execution.

## Concepts
- Chrome Cookies SQLite database
- cookie metadata inspection
- Playwright chromium caches
- macOS Keychain encryption

## Files
- `~/Library/Application Support/Google/Chrome/Default/Cookies`
- `~/Library/Caches/ms-playwright`

_Importance: 2 · Confidence: 1_
