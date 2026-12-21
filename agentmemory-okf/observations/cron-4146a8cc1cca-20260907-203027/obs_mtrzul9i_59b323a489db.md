---
type: Error
title: himalaya message read fails: --id flag not supported
description: CLI syntax error when attempting to read email 112098
resource: agentmemory://observation/obs_mtrzul9i_59b323a489db
tags: ["himalaya CLI", "email reading", "CLI argument syntax error", "positional arguments", "error"]
timestamp: 2026-09-08T01:31:38.403035+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_203027
importance: 3
confidence: 1
---
# Summary

An attempt to read email message ID 112098 with himalaya failed because the --id flag does not exist in this CLI version. The message ID should be supplied as a positional argument instead, so the command needs to be retried as "himalaya message read --account default 112098".

## Facts
- Command run: himalaya message read --account default --id 112098 2>&1
- himalaya rejected the argument: "error: unexpected argument '--id' found"
- Correct syntax from usage message: himalaya message read <--account <NAME>> <ID>...
- ID must be passed positionally, e.g. himalaya message read --account default 112098
- Exit code reported as 0 despite the error output

## Concepts
- himalaya CLI
- email reading
- CLI argument syntax error
- positional arguments

_Importance: 3 · Confidence: 1_
