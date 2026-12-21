---
type: Error
title: himalaya envelope list fails: -s is --page-size, not sort
description: Attempted JSON envelope listing with short flag -s date
resource: agentmemory://observation/obs_mtusk5z6_10077eb125be
tags: ["himalaya CLI", "email envelope listing", "CLI flag parsing", "page-size vs sort option", "error"]
timestamp: 2026-09-10T00:30:53.248112+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_193030
importance: 2
confidence: 1
---
# Summary

The himalaya envelope list command was invoked to list mail as JSON sorted by date, but the -s flag maps to --page-size and rejected the value "date". Sorting must use a different flag (e.g. --sort or no short form), and the pipeline masked the failure with exit code 0.

## Facts
- Command: himalaya envelope list --account default -s date -o json 2>&1 | head -c 6000
- Error: "invalid value 'date' for '--page-size <NUMBER>': invalid digit found in string"
- In this himalaya version, -s is the short form of --page-size and expects a number, not a sort field
- Pipeline exit code reported as 0 because head succeeded; the himalaya invocation itself errored
- Output format flag -o json appears accepted (no error about it)

## Concepts
- himalaya CLI
- email envelope listing
- CLI flag parsing
- page-size vs sort option

_Importance: 2 · Confidence: 1_
