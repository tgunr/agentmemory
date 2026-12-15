---
type: CommandRun
title: Test himalaya envelope list command
description: Verifying backend capability for listing envelopes in INBOX
resource: agentmemory://observation/obs_mtcylz8z_8940464f223a
tags: ["CLI error handling", "backend configuration", "himalaya envelope list", "commandrun"]
timestamp: 2026-08-28T13:00:24.369709+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_080010
importance: 5
confidence: 1
---
# Summary

An attempt to list envelopes in the INBOX folder via the himalaya CLI failed. The error suggests that the backend is either unconfigured or lacks support for the envelope listing feature.

## Facts
- Command: himalaya envelope list --folder INBOX
- Error: cannot list envelopes: feature not available, or backend configuration for this functionality is not set
- Exit code: 0 despite error message

## Concepts
- CLI error handling
- backend configuration
- himalaya envelope list

_Importance: 5 · Confidence: 1_
