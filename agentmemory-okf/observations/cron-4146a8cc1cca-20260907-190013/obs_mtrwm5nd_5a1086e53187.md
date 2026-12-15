---
type: CommandRun
title: Failed himalaya message show command
description: Attempting to retrieve messages via himalaya CLI
resource: agentmemory://observation/obs_mtrwm5nd_5a1086e53187
tags: ["CLI subcommand error", "himalaya cli", "commandrun"]
timestamp: 2026-09-08T00:01:06.068209+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_190013
importance: 2
confidence: 1
---
# Summary

An attempt was made to list messages using the 'himalaya' CLI tool, but the 'show' subcommand does not exist. The user needs to check the available subcommands for 'himalaya message' via the help menu.

## Facts
- Command executed: himalaya message show --account default 112107
- Command failed with error: unrecognized subcommand 'show'
- Exit code was 0 despite the error message being printed to stderr

## Concepts
- CLI subcommand error
- himalaya cli

_Importance: 2 · Confidence: 1_
