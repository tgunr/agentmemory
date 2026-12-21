---
type: CommandRun
title: Extracted search UI strings from ps_search.js
description: Inline Python regex scan of /tmp/ps_search.js returned sorted unique quoted string samples.
resource: agentmemory://observation/obs_mudtispl_95ae7afae162
tags: ["Python regex extraction", "string literal scanning", "search UI strings", "ARIA attributes", "CSS class names", "commandrun"]
timestamp: 2026-09-23T08:05:26.355905+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 2
confidence: 1
---
# Summary

An inline Python script scanned /tmp/ps_search.js for quoted string literals and printed a sorted unique sample of the first 80 matches. The results reveal search-related UI copy, component/class identifiers, ARIA attributes, and CSS-style class names. This helps map the search feature's text and naming conventions in the bundled JavaScript.

## Facts
- Ran an inline Python 3 heredoc after cd /tmp with a 60-second timeout.
- Read /tmp/ps_search.js as UTF-8 with errors ignored.
- Regex matched double-quoted strings starting with a letter and containing 2 to 30 characters from letters, digits, spaces, underscores, and hyphens.
- Printed a sorted unique list limited to the first 80 matches, so the output is a sample rather than necessarily all literals.
- Results included search UI labels and validation text such as Advanced Search, BasicSearch, Quick Search, Search history, Clear Search History, Input must be a complete range, and Maximum length is 20.
- Results also included component/class/ARIA identifiers such as advancedSearch, basicSearchInputBox, adv-search-empty-warning, advanced-search__clear, basic-search__field-label, basicsearch-icon, aria-label, and aria-expanded.
- Command exited with code 0 and no error output.

## Concepts
- Python regex extraction
- string literal scanning
- search UI strings
- ARIA attributes
- CSS class names

## Files
- `/tmp/ps_search.js`

_Importance: 2 · Confidence: 1_
