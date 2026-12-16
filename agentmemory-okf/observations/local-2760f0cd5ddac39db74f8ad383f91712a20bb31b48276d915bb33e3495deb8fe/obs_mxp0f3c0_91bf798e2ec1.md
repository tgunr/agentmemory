---
type: Error
title: Terminal command failed: himalaya envelope search
description: Error parsing Gmail search query
resource: agentmemory://observation/obs_mxp0f3c0_91bf798e2ec1
tags: ["CLI syntax error", "Gmail search query", "himalaya envelope", "error"]
timestamp: 2026-12-15T18:03:05.760250+00:00
source: agentmemory
session_id: local-2760f0cd5ddac39db74f8ad383f91712a20bb31b48276d915bb33e3495deb8fe
importance: 3
confidence: 1
---
# Summary

The attempt to search Gmail via the Himalaya CLI failed due to a syntax error in the query string. The parser failed to differentiate between the search term and the subsequent flag, suggesting the query string needs proper delimitation or operators.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail "body deadline" --page-size 20
- Error: cannot parse search emails query `body deadline --page-size 20`
- Parsing error indicates missing space, 'and', or 'or' between 'deadline' and '--page-size'
- Exit code: 1

## Concepts
- CLI syntax error
- Gmail search query
- himalaya envelope

_Importance: 3 · Confidence: 1_
