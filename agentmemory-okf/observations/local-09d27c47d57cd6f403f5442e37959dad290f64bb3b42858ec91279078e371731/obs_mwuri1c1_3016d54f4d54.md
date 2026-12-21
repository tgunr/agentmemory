---
type: Error
title: himalaya envelope list rejects positional query argument
description: Cron email check failed with exit code 2
resource: agentmemory://observation/obs_mwuri1c1_3016d54f4d54
tags: ["himalaya CLI", "email search query syntax", "cron job failure", "command-line argument error", "error"]
timestamp: 2026-11-24T14:00:21.313526+00:00
source: agentmemory
session_id: local-09d27c47d57cd6f403f5442e37959dad290f64bb3b42858ec91279078e371731
importance: 3
confidence: 1
---
# Summary

A scheduled cron task tried to list unseen emails newer than 2026-11-22 using the himalaya CLI, but the query string was supplied as a positional argument, which the CLI rejects. The command aborted with exit code 2 so no messages were fetched; the query needs to be passed via the correct himalaya option syntax.

## Facts
- Command: date '+%F %T %Z'; command -v gws; command -v gog; command -v himalaya; himalaya envelope list --account default --page-size 35 'after 2026-11-22 and not flag seen'
- Exit code 2 with error "unexpected argument 'after 2026-11-22 and not flag seen' found"
- himalaya is installed at /opt/homebrew/bin/himalaya; gws and gog are not found
- System time at run: 2026-11-24 08:00:21 CST
- Search query must be passed as an option (e.g. --query) or via --help usage, not as a bare positional argument

## Concepts
- himalaya CLI
- email search query syntax
- cron job failure
- command-line argument error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
