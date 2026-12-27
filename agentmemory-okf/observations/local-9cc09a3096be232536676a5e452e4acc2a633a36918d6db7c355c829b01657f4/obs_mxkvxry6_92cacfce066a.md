---
type: Search
title: Search print.html for URL/path patterns and search-related identifiers
description: Reconnaissance of /tmp/atomm/print.html for routing and search selectors
resource: agentmemory://observation/obs_mxkvxry6_92cacfce066a
tags: ["HTML reconnaissance", "Ant Design select", "sidebar search", "search"]
timestamp: 2026-12-12T20:46:34.686437+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 2
confidence: 1
---
# Summary

A grep-based reconnaissance of print.html in /tmp/atomm found no "allpage" paths but identified Ant Design select search internals and sidebar search UI classes (sidebar-search, sidebar-search__box, sidebar-search__label). This helps locate the search component markup and styling hooks in the rendered page.

## Facts
- Command ran in /tmp/atomm against print.html
- First grep for 'allpage[a-z/]*' produced no matches
- Second grep found ant-select-selection-search, ant-select-selection-search-input, ant-select-selection-search-mirror
- Second grep found "search", "sidebar-search", "sidebar-search__box", "sidebar-search__label"
- Exit code 0, no error

## Concepts
- HTML reconnaissance
- Ant Design select
- sidebar search

## Files
- `/tmp/atomm/print.html`

_Importance: 2 · Confidence: 1_
