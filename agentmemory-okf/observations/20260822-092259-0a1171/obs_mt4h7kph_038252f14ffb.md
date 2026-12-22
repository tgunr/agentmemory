---
type: Search
title: Search for api_key in Hermes config
description: /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mt4h7kph_038252f14ffb
tags: ["configuration file search", "api_key", "environment variable substitution", "search"]
timestamp: 2026-08-22T14:31:09.458499+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 3
confidence: 1
---
# Summary

A file search for "api_key" in the Hermes configuration file returned 18 occurrences. Most entries use empty string values, two lines reference "not-needed", and one line references the KILOCODE_API_KEY environment variable for substitution.

## Facts
- 18 total matches for pattern "api_key" found in config.yaml
- Lines 70, 78, 109 contain "api_key: not-needed"
- Line 96 contains "api_key: ${KILOCODE_API_KEY}"
- Lines 296 through 370 and line 520 contain "api_key: ''"

## Concepts
- configuration file search
- api_key
- environment variable substitution

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
