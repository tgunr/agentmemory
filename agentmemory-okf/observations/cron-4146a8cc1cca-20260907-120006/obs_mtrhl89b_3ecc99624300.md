---
type: CommandRun
title: Attempt to list Himalaya envelopes
description: Checking himalaya installation and listing recent envelopes
resource: agentmemory://observation/obs_mtrhl89b_3ecc99624300
tags: ["CLI syntax error", "himalaya CLI", "email client", "commandrun"]
timestamp: 2026-09-07T17:00:28.554296+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_120006
importance: 2
confidence: 1
---
# Summary

The user attempted to list the 5 most recent envelopes using the himalaya CLI. The command failed due to a syntax error where the --limit flag was misparsed as part of the search query string.

## Facts
- himalaya is installed at /opt/homebrew/bin/himalaya
- Command failed because --limit 5 was interpreted as a search query rather than a flag
- The parser expected query terms like 'not', 'date', 'before', etc., instead of the provided limit flag

## Concepts
- CLI syntax error
- himalaya CLI
- email client

_Importance: 2 · Confidence: 1_
