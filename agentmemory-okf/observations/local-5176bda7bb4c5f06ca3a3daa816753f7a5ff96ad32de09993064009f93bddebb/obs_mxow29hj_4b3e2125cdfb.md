---
type: CommandRun
title: Himalaya envelope search failed
description: Terminal command error when searching Gmail
resource: agentmemory://observation/obs_mxow29hj_4b3e2125cdfb
tags: ["CLI query syntax", "Gmail search operators", "himalaya envelope", "commandrun"]
timestamp: 2026-12-15T16:01:08.743555+00:00
source: agentmemory
session_id: local-5176bda7bb4c5f06ca3a3daa816753f7a5ff96ad32de09993064009f93bddebb
importance: 4
confidence: 1
---
# Summary

An attempt to search Gmail emails using the Himalaya CLI failed because the query syntax `SINCE` is invalid. The tool's parser does not recognize 'SINCE' and suggests alternative keywords for date filtering.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail "SINCE 2026-12-14"
- Error: cannot parse search emails query `SINCE 2026-12-14`
- The parser expected keywords like `not`, `date`, `after`, `from`, `to`, `subject`, `body`, or `flag`
- Exit code 1

## Concepts
- CLI query syntax
- Gmail search operators
- himalaya envelope

_Importance: 4 · Confidence: 1_
