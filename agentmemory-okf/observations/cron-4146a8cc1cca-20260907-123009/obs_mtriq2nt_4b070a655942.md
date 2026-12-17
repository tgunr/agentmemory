---
type: CommandRun
title: Failed to read Himalaya message
description: Attempted to fetch message with ID 112099 via CLI
resource: agentmemory://observation/obs_mtriq2nt_4b070a655942
tags: ["CLI syntax error", "himalaya cli", "commandrun"]
timestamp: 2026-09-07T17:32:14.195669+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_123009
importance: 2
confidence: 1
---
# Summary

An attempt was made to read a specific Himalaya message using the CLI. The command failed because the 'id' keyword was passed as an argument where a numeric ID was expected, causing a parsing error.

## Facts
- Command used: himalaya message read --account default id 112099
- Error: invalid value 'id' for '<ID>...': invalid digit found in string
- The command syntax appears to incorrectly include the literal word 'id' before the identifier

## Concepts
- CLI syntax error
- himalaya cli

_Importance: 2 · Confidence: 1_
