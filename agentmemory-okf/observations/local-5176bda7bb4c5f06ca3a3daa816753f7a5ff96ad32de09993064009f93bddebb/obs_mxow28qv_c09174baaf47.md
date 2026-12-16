---
type: Error
title: Himalaya envelope search query failure
description: Command failed due to syntax error in search query
resource: agentmemory://observation/obs_mxow28qv_c09174baaf47
tags: ["CLI syntax error", "email search query", "himalaya CLI", "error"]
timestamp: 2026-12-15T16:01:07.783956+00:00
source: agentmemory
session_id: local-5176bda7bb4c5f06ca3a3daa816753f7a5ff96ad32de09993064009f93bddebb
importance: 3
confidence: 1
---
# Summary

An attempt to search for emails using the 'SINCE' keyword failed because the Himalaya CLI parser does not recognize it. The tool output suggests using alternative operators like 'after', 'from', or 'date' instead.

## Facts
- Command attempted: /opt/homebrew/bin/himalaya envelope search --account default "SINCE 2026-12-14"
- Error: cannot parse search emails query `SINCE 2026-12-14`
- Expected keywords: not, date, after, from, to, subject, body, flag, or nested filter
- The keyword 'SINCE' is not a valid operator for the Himalaya CLI

## Concepts
- CLI syntax error
- email search query
- himalaya CLI

_Importance: 3 · Confidence: 1_
