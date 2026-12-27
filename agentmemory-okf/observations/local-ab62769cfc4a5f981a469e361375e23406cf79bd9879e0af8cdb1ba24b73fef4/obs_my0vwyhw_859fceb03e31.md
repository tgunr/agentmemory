---
type: CommandRun
title: himalaya envelope list failed on unexpected argument
description: Attempted to list recent envelopes with date filter
resource: agentmemory://observation/obs_my0vwyhw_859fceb03e31
tags: ["himalaya CLI", "email envelope listing", "CLI argument parsing", "commandrun"]
timestamp: 2026-12-24T01:30:15.332864+00:00
source: agentmemory
session_id: local-ab62769cfc4a5f981a469e361375e23406cf79bd9879e0af8cdb1ba24b73fef4
importance: 2
confidence: 1
---
# Summary

A cron-triggered attempt to list email envelopes from the default account using a positional "after 2026-12-22" filter failed because himalaya's envelope list subcommand does not accept that argument. The date filtering syntax needs to be revisited, likely via a supported option.

## Facts
- Command: cd ~; /opt/homebrew/bin/himalaya envelope list --account default --page-size 60 "after 2026-12-22"
- Error: unexpected argument 'after 2026-12-22' found
- Exit code: 0 (error printed to stderr/stdout)
- himalaya envelope list usage does not accept positional date filter argument

## Concepts
- himalaya CLI
- email envelope listing
- CLI argument parsing

_Importance: 2 · Confidence: 1_
