---
type: CommandRun
title: Himalaya CLI command failed
description: Attempting to list envelopes for a specific date
resource: agentmemory://observation/obs_mxj20ili_eb8a01c760f7
tags: ["CLI argument error", "himalaya CLI", "commandrun"]
timestamp: 2026-12-11T14:01:07.878640+00:00
source: agentmemory
session_id: local-d133cf5420c159cb6c072ad6330a02f54fd44e723c53c6df15d6a3a58c42d56d
importance: 3
confidence: 1
---
# Summary

An attempt was made to list email envelopes using the himalaya CLI with a date filter. The command failed because 'date' is not a valid argument for the 'envelope list' command, suggesting incorrect CLI syntax.

## Facts
- The command 'himalaya envelope list --account default --page-size 50 date 2026-12-11' failed with exit code 2.
- The error message indicates 'unexpected argument 'date' found'.
- The 'default' account exists with imap and smtp backends.

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 3 · Confidence: 1_
