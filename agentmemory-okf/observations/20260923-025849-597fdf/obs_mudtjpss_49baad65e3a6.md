---
type: CommandRun
title: Inspected radaris.html domain transfer page
description: Viewed first 80 lines of HTML file in /tmp
resource: agentmemory://observation/obs_mudtjpss_49baad65e3a6
tags: ["HTML inspection", "terminal command", "domain transfer notice", "commandrun"]
timestamp: 2026-09-23T08:06:09.240238+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

Ran a terminal command to inspect the first 80 lines of /tmp/radaris.html, splitting HTML tags onto separate lines and filtering empty lines. The output reveals a court-order domain transfer notice page for Radaris.com with custom CSS variables and Crimson Pro typography. This is a read-only inspection of a static HTML file.

## Facts
- Command: cd /tmp && sed -n '1,80p' radaris.html | tr '<' '\\n<' | grep -viE '^\\s*$' | head -30
- File: /tmp/radaris.html
- Page title: This Domain Has Been Transferred by Court Order — Radaris.com
- HTML uses Crimson Pro font via Google Fonts
- CSS variables include --ink, --ink-soft, --paper, --card, --navy, --link, --domain, --rule
- Body has 14px solid #111 border-top and serif font stack
- Exit code: 0, no errors

## Concepts
- HTML inspection
- terminal command
- domain transfer notice

## Files
- `/tmp/radaris.html`

_Importance: 3 · Confidence: 1_
