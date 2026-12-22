---
type: CommandRun
title: Himalaya email search returned no envelope rows
description: Checked default and gmail accounts for 2026-12-20 and 2026-12-21
resource: agentmemory://observation/obs_mxxfmcgg_703eeb60b31d
tags: ["himalaya CLI", "envelope search", "shell loop", "Python output parsing", "commandrun"]
timestamp: 2026-12-21T15:30:47.824864+00:00
source: agentmemory
session_id: local-fc89f24cc7848ea4794a76c0547378cbac69fd9d9cb3ee6f213e3f8712e53bbc
importance: 3
confidence: 1
---
# Summary

The cron job attempted to inspect recent email envelopes across two accounts and two dates. The search produced header lines but no parsed message rows, suggesting either no matching mail or that the output format did not match the filter.

## Facts
- Ran a shell loop from /tmp using /opt/homebrew/bin/himalaya envelope search for accounts default and gmail on dates 2026-12-20 and 2026-12-21, with --page-size 200 and timeout 240.
- Piped himalaya output through a Python filter that kept lines containing the box-drawing character and at least six cells, then printed selected columns.
- Command completed with exit_code 0 and no error message; output contained only the four section headers and no envelope rows.

## Concepts
- himalaya CLI
- envelope search
- shell loop
- Python output parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
