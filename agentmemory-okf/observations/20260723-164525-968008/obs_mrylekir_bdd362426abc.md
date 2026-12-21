---
type: Search
title: Python file search failed due to ripgrep regex error
description: Search for *.py files in /Users/davec/.hermes returned zero results because the pattern was invalid for ripgrep
resource: agentmemory://observation/obs_mrylekir_bdd362426abc
tags: ["ripgrep regex syntax", "file search", "glob pattern", "search"]
timestamp: 2026-07-24T07:02:14.870072+00:00
source: agentmemory
session_id: 20260723_164525_968008
importance: 1
confidence: 1
---
# Summary

An attempt to find Python files under /Users/davec/.hermes failed because ripgrep interpreted *.py as a regex with a repetition operator lacking an expression. This means no file results should be trusted from that search; the query needs to be corrected before retrying.

## Facts
- Searched path /Users/davec/.hermes with pattern *.py, context 3, limit 20, and output_mode files_only.
- Search reported total_count 0 but actually failed with an rg regex parse error: repetition operator missing expression at (?:*.py).
- The pattern *.py is not valid ripgrep syntax; it likely needs a glob or escaped regex form such as \*.py or a proper glob pattern.

## Concepts
- ripgrep regex syntax
- file search
- glob pattern

## Files
- `/Users/davec/.hermes`

_Importance: 1 · Confidence: 1_
