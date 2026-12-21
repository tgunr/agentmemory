---
type: Error
title: himalaya message read rejected 'id' keyword argument
description: CLI syntax error when attempting to read email 112103
resource: agentmemory://observation/obs_mtriq52d_d780dff96555
tags: ["himalaya CLI", "email reading", "CLI argument parsing", "positional arguments", "error"]
timestamp: 2026-09-07T17:32:17.314775+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_123009
importance: 2
confidence: 1
---
# Summary

The agent tried to read email ID 112103 via the himalaya mail CLI but passed a literal "id" keyword that the positional argument parser rejected as non-numeric. The message was not read; the command must be retried without the "id" token so the ID is parsed as an integer.

## Facts
- Command: himalaya message read --account default id 112103
- Error: invalid value 'id' for '<ID>...': invalid digit found in string
- The himalaya CLI expects positional numeric IDs, not an 'id' keyword
- Correct form is likely: himalaya message read --account default 112103
- Process exit_code reported as 0 despite the error message

## Concepts
- himalaya CLI
- email reading
- CLI argument parsing
- positional arguments

_Importance: 2 · Confidence: 1_
