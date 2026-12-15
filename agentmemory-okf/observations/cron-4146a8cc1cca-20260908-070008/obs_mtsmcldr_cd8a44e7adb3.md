---
type: CommandRun
title: Himalaya CLI command failure
description: Attempting to list emails with formatting flags
resource: agentmemory://observation/obs_mtsmcldr_cd8a44e7adb3
tags: ["CLI argument parsing", "Email client CLI", "himalaya CLI", "commandrun"]
timestamp: 2026-09-08T12:01:29.910945+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_070008
importance: 3
confidence: 1
---
# Summary

An attempt to list emails from the inbox using the Himalaya CLI failed because the command syntax incorrectly passed formatting flags as part of the search query. This indicates a mismatch between the user's command structure and the CLI's argument parser requirements.

## Facts
- Command: himalaya envelope list --account default --folder inbox --limit 100 -o json
- Error: CLI parser failed to recognize --limit and -o as valid search query parameters
- The CLI expects specific search filters (not, date, before, after, from, to, subject, body, flag) instead of these flags in the current context

## Concepts
- CLI argument parsing
- Email client CLI
- himalaya CLI

_Importance: 3 · Confidence: 1_
