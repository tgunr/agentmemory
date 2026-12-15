---
type: CommandRun
title: Himalaya CLI command failed
description: Attempting to list envelopes via terminal
resource: agentmemory://observation/obs_mx4rlqnr_7cf1d2681fb8
tags: ["CLI configuration", "himalaya cli", "backend configuration", "commandrun"]
timestamp: 2026-12-01T14:00:55.863260+00:00
source: agentmemory
session_id: local-2180d142f551bc49eda59f2b923f7ed954682fe716300c69c2f10d543ea85dec
importance: 4
confidence: 1
---
# Summary

The attempt to list envelopes using the Himalaya CLI failed because the tool cannot automatically determine which backend to use for the 'default' account. This indicates a configuration issue where the backend provider is not explicitly defined or detected.

## Facts
- Command executed: himalaya envelope list --account default --page-size 50 --json
- Error message: No backend matching `auto` is configured for this account
- Exit code: 1

## Concepts
- CLI configuration
- himalaya cli
- backend configuration

_Importance: 4 · Confidence: 1_
