---
type: CommandRun
title: Extracted 14 Amazon cookies from Chrome
description: Terminal command ran a Python cookie extraction script and reported success
resource: agentmemory://observation/obs_my1hqij8_0febdab9db55
tags: ["Chrome cookie extraction", "Amazon session cookies", "Python command-line script", "terminal tool use", "commandrun"]
timestamp: 2026-12-24T11:41:06.260997+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 6
confidence: 1
---
# Summary

A terminal command ran a Python script to extract Chrome cookies into /tmp/amazon_cookies.json. The script succeeded and reported 14 Amazon cookies across .amazon.com and www.amazon.com. No cookie values were printed, only metadata such as domain, name, length, and expiry.

## Facts
- Command: python3 /tmp/amazon_extract_chrome_cookies.py /tmp/amazon_cookies.json 2>&1 | head -20; it exited with code 0 after 29136 ms.
- The script reported extracting 14 cookies and wrote them to /tmp/amazon_cookies.json.
- Cookie domains were 12 under .amazon.com and 2 under www.amazon.com.
- Cookie names included at-main, i18n-prefs, lc-main, sess-at-main, session-id, session-id-time, sso-state-main, sst-main, ubid-main, session-token, __Secure-id_dbp, x-main, rx, and csm-hit.
- Reported cookie lengths ranged from 3 to 503 characters, and Unix expiry timestamps ranged from 1798109700 to 1832429620.

## Concepts
- Chrome cookie extraction
- Amazon session cookies
- Python command-line script
- terminal tool use

## Files
- `/tmp/amazon_extract_chrome_cookies.py`
- `/tmp/amazon_cookies.json`

_Importance: 6 · Confidence: 1_
