---
type: CommandRun
title: Failed email search with himalaya
description: Attempting to list emails in INBOX for a specific date
resource: agentmemory://observation/obs_mtxi3gmi_c338e0f13fe5
tags: ["CLI syntax error", "email query language", "himalaya CLI", "commandrun"]
timestamp: 2026-09-11T22:01:16.254243+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_170053
importance: 2
confidence: 1
---
# Summary

The attempt to list emails from the INBOX folder for a specific date using the himalaya CLI failed due to a query syntax error. The tool's parser rejected the combination of 'folder' and 'date' filters.

## Facts
- Command: himalaya envelope list --account default folder INBOX date 2026-09-11
- Error: Syntax error in query parsing
- Expected syntax error suggests `folder` or `date` keywords are not recognized in this sequence or format, expecting `from` or `flag` instead

## Concepts
- CLI syntax error
- email query language
- himalaya CLI

_Importance: 2 · Confidence: 1_
