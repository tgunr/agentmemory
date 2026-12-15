---
type: FileRead
title: Read update_cmd.py snippet
description: Examining CLI output logic for session database upgrades
resource: agentmemory://observation/obs_mt4o55za_05f9d05efb7d
tags: ["CLI UX patterns", "storage optimization", "stateful notifications", "skill consolidation", "fileread"]
timestamp: 2026-08-22T17:45:14.371894+00:00
source: agentmemory
session_id: 20260822_124001_f9efd0
importance: 3
confidence: 1
---
# Summary

The user is inspecting the implementation of the 'hermes update' command. The code reveals how the CLI communicates database optimization opportunities and curator-driven skill renames to the user.

## Facts
- Lines 652-674 implement logic to inform users about storage reclamation (~60% savings) via 'hermes sessions optimize-storage'.
- Lines 676-692 define '_print_curator_recent_run_notice', which surfaces recent skill consolidations from the curator to the user during 'hermes update'.
- The curator run summary is designed to be shown only once via a 'last_run_summary_shown_at' state stamp.

## Concepts
- CLI UX patterns
- storage optimization
- stateful notifications
- skill consolidation

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/update_cmd.py`

_Importance: 3 · Confidence: 1_
