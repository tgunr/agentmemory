---
type: Search
title: Search for "print-projects" in /tmp/atomm JS bundles
description: Found three bundle files containing the literal and an i18n key
resource: agentmemory://observation/obs_mxkvxuj5_e80664e5be1e
tags: ["grep search", "minified JavaScript bundle", "i18n key", "search"]
timestamp: 2026-12-12T20:46:38.033286+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 4
confidence: 1
---
# Summary

The search identified three minified JavaScript bundles referencing "print-projects". A narrower quoted-string search found the localization key "common.label.print_projects" plus a large minified quoted substring, but the latter was truncated and its source file was not shown because filenames were suppressed.

## Facts
- Files containing "print-projects": C9dI9SxQ.js, DPoPcDB6.js, Dt_dVLVO.js
- Quoted-string search found "common.label.print_projects" once
- Output also contained one very large minified quoted match including "print-projects"; full value was truncated in the tool output

## Concepts
- grep search
- minified JavaScript bundle
- i18n key

## Files
- `/tmp/atomm/C9dI9SxQ.js`
- `/tmp/atomm/DPoPcDB6.js`
- `/tmp/atomm/Dt_dVLVO.js`

_Importance: 4 · Confidence: 1_
