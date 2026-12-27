---
type: CommandRun
title: Himalaya message read failed due to invalid --preview flag
description: Attempted to read message IDs 369972 and 369973
resource: agentmemory://observation/obs_mxyx6vep_3b37e18f3fcf
tags: ["himalaya CLI", "email message read", "commandrun"]
timestamp: 2026-12-22T16:30:25.153531+00:00
source: agentmemory
session_id: local-6aa965314b9926a884c9f15899326325a8a4df3c8f8affb76973599b68ec09bc
importance: 3
confidence: 1
---
# Summary

Attempted to preview two email messages via the himalaya CLI, but the --preview flag is not recognized by this version. The command should be retried without the --preview flag.

## Facts
- Command: himalaya message read --account default --preview <id>
- Flag --preview is not supported by this himalaya version
- Correct usage: himalaya message read --account <NAME> <ID>
- Both message IDs 369972 and 369973 failed with "unexpected argument '--preview' found"

## Concepts
- himalaya CLI
- email message read

_Importance: 3 · Confidence: 1_
