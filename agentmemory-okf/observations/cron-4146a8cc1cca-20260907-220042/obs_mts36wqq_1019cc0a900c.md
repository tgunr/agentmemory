---
type: CommandRun
title: Failed himalaya message read command
description: Attempted to read a specific Himalaya message by ID
resource: agentmemory://observation/obs_mts36wqq_1019cc0a900c
tags: ["CLI argument parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-09-08T03:05:11.999957+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_220042
importance: 2
confidence: 1
---
# Summary

An attempt was made to read a Himalaya message using an incorrect CLI argument structure. The '--id' flag is not recognized; instead, the ID should be passed as a positional argument after the account name.

## Facts
- Command used: himalaya message read --account default --id 112099
- The CLI tool rejected the '--id' flag
- Correct usage syntax is: himalaya message read <--account <NAME>> <ID>...

## Concepts
- CLI argument parsing
- himalaya CLI

_Importance: 2 · Confidence: 1_
