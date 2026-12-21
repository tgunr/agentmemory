---
type: CommandRun
title: himalaya envelope list failed: -s parsed as --page-size
description: Attempt to list email envelopes sorted by date as JSON errored out
resource: agentmemory://observation/obs_mtwzvm48_72506b67ee7c
tags: ["himalaya CLI", "email envelope listing", "CLI flag ambiguity", "JSON output", "commandrun"]
timestamp: 2026-09-11T13:31:17.045422+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_083053
importance: 2
confidence: 1
---
# Summary

An attempt to list himalaya email envelopes for the default account in JSON format with date sorting failed because the -s flag was bound to --page-size rather than a sort option. The correct sort flag or its long form needs to be checked via --help before retrying.

## Facts
- Command run: himalaya envelope list --account default -s date -o json 2>&1 | head -c 3000
- Error: invalid value 'date' for '--page-size <NUMBER>': invalid digit found in string
- The -s short flag maps to --page-size, not a sort option, so 'date' was rejected
- Reported exit_code is 0 (pipeline masked the failure via head)

## Concepts
- himalaya CLI
- email envelope listing
- CLI flag ambiguity
- JSON output

_Importance: 2 · Confidence: 1_
