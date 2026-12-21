---
type: file_write
title: Write Playwright diagnostic script for Amazon login flow
description: Diagnose session state after Amazon sign-in by dumping homepage HTML and counting nav hooks
resource: agentmemory://observation/obs_mxuwc2ko_571c81f5e2a2
tags: ["Playwright", "launch_persistent_context", "browser session persistence", "Amazon login flow", "login state detection", "HTML dump inspection", "file_write"]
timestamp: 2026-12-19T20:55:23.400822+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 4
confidence: 1
---
# Summary

A diagnostic Playwright script was written to observe the Amazon login flow: it launches a persistent Chromium context, opens the Amazon account homepage, waits for a redirect to /ap/ sign-in pages, and after returning to the homepage dumps HTML to /tmp/amz-home.html while counting login/logout nav hooks. This is meant to verify whether a session actually becomes authenticated after sign-in and which DOM markers reliably indicate it.

## Facts
- Created /tmp/amz-login-diag2.py (1070 bytes, dirs created, lint OK, verified)
- Script uses Playwright sync API launch_persistent_context with a temp profile prefixed "amz-diag2-" and headless=False
- Navigates to https://www.amazon.com/gp/css/homepage.html and polls every 5s for up to 240s
- Detects sign-in pages by presence of "/ap/" in the URL path; once "/ap/" was seen and then left, waits 4s and dumps page.content() to /tmp/amz-home.html
- After dump, counts occurrences of hooks: nav-item-signout, nav-link-accountList, signOut, ap_email, nav-signin-tooltip

## Concepts
- Playwright
- launch_persistent_context
- browser session persistence
- Amazon login flow
- login state detection
- HTML dump inspection

## Files
- `/tmp/amz-login-diag2.py`
- `/tmp/amz-home.html`

_Importance: 4 · Confidence: 1_
