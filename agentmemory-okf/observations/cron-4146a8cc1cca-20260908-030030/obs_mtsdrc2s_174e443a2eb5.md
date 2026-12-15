---
type: CommandRun
title: Himalaya envelope list failed
description: Attempting to list recent emails via CLI
resource: agentmemory://observation/obs_mtsdrc2s_174e443a2eb5
tags: ["CLI query parsing", "email client CLI", "himalaya", "commandrun"]
timestamp: 2026-09-08T08:01:01.147416+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_030030
importance: 3
confidence: 1
---
# Summary

The attempt to list emails from the inbox using a date filter failed due to a syntax error in the himalaya CLI query. The parser expects a different structure when combining date filters and mailbox specifications.

## Facts
- Command used: himalaya envelope list --account default date '>= 2026-09-08T07:01:43Z' mailbox inbox
- Error: parser failure at the mailbox specification
- The query syntax for 'date' and 'mailbox' is causing a parsing error in the himalaya tool

## Concepts
- CLI query parsing
- email client CLI
- himalaya

_Importance: 3 · Confidence: 1_
