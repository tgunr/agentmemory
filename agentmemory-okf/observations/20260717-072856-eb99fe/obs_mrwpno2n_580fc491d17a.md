---
type: Error
title: File search failed due to regex error
description: Attempted to search for files using glob pattern in search_files
resource: agentmemory://observation/obs_mrwpno2n_580fc491d17a
tags: ["regex syntax error", "glob vs regex", "ripgrep error", "error"]
timestamp: 2026-07-22T23:25:45.494057+00:00
source: agentmemory
session_id: 20260717_072856_eb99fe
importance: 2
confidence: 1
---
# Summary

The user attempted to find files matching a glob pattern, but the tool interpreted the input as a regular expression. This caused the search to fail because the asterisk had no preceding character to quantify.

## Facts
- Search pattern used: "*.server*"
- Error: ripgrep (rg) failed to parse the pattern as a valid regex
- The error "repetition operator missing expression" indicates the asterisk was treated as a regex quantifier instead of a glob wildcard

## Concepts
- regex syntax error
- glob vs regex
- ripgrep error

_Importance: 2 · Confidence: 1_
