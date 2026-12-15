---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempting to list email envelopes using himalaya CLI
resource: agentmemory://observation/obs_mxofz2rs_d24b658ba05f
tags: ["CLI argument error", "himalaya CLI", "email envelope listing", "commandrun"]
timestamp: 2026-12-15T08:30:46.216687+00:00
source: agentmemory
session_id: local-1aea634bef6d505f9a6600cfa40b67eca30afa11bf28c863e9ae162d558cf0f0
importance: 3
confidence: 1
---
# Summary

An attempt was made to list email envelopes using the himalaya CLI with the -f flag. The command failed because the '-f' argument is not recognized by the 'himalaya envelope list' command, indicating an incorrect CLI usage or outdated documentation/knowledge.

## Facts
- The command used the '-f' flag which resulted in an error
- Error message: "error: unexpected argument '-f' found"
- The command attempted to list envelopes for 'default' and 'gmail' accounts
- Exit code for both sub-commands was 0 despite the CLI error message

## Concepts
- CLI argument error
- himalaya CLI
- email envelope listing

_Importance: 3 · Confidence: 1_
