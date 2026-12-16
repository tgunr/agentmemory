---
type: CommandRun
title: Mobile responsiveness check via iframe
description: Testing layout constraints on /admin/forgot-password.php
resource: agentmemory://observation/obs_mxos68wv_47f42a426b3c
tags: ["mobile responsiveness", "iframe emulation", "viewport width", "CSS layout testing", "commandrun"]
timestamp: 2026-12-15T14:12:16.159626+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 3
confidence: 1
---
# Summary

Executed a JavaScript snippet via browser_exec to verify the responsive layout of the forgot-password page. The test confirmed that the email input and submit button are correctly sized to match each other at a 390px viewport width without causing horizontal overflow.

## Facts
- Used a same-origin iframe (390x844px) to emulate mobile viewport width.
- Viewport width (vw) reported as 390.
- Email input width: 320px.
- Submit button width: 320px.
- btnFull is true, indicating the button matches the width of the email input.
- No overflow detected (overflow: false).

## Concepts
- mobile responsiveness
- iframe emulation
- viewport width
- CSS layout testing

## Files
- `/admin/forgot-password.php`

_Importance: 3 · Confidence: 1_
