---
type: CommandRun
title: Himalaya CLI search error
description: Attempting to search Gmail inbox for specific subject
resource: agentmemory://observation/obs_mxox0us6_d1b8b19d4ffe
tags: ["CLI syntax error", "email search query", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T16:28:02.646618+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 3
confidence: 1
---
# Summary

The attempt to search for emails with the subject "mail test" using the himalaya CLI failed. The parser rejected the syntax, suggesting that the search query and the limit flag (-s 10) are not being correctly separated or parsed according to the tool's grammar.

## Facts
- Command used: himalaya envelope search --account gmail -m INBOX 'subject "mail test"' -s 10
- Error: Cannot parse search emails query due to unexpected '-' character
- Parser error indicates a missing space, 'and', 'or', or end of input near '-s 10'

## Concepts
- CLI syntax error
- email search query
- himalaya CLI

_Importance: 3 · Confidence: 1_
