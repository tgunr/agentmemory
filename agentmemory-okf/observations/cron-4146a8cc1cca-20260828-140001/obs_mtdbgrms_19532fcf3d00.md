---
type: CommandRun
title: Attempted to list Himalaya envelopes
description: Executing 'himalaya envelope list' via terminal
resource: agentmemory://observation/obs_mtdbgrms_19532fcf3d00
tags: ["CLI configuration", "backend configuration", "himalaya", "commandrun"]
timestamp: 2026-08-28T19:00:16.225765+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_140001
importance: 2
confidence: 1
---
# Summary

The user attempted to list available envelopes using the Himalaya CLI tool. The operation failed because the feature is either unavailable or the backend is not configured correctly.

## Facts
- Command 'himalaya envelope list -a default' failed
- Error message: "cannot list envelopes: feature not available, or backend configuration for this functionality is not set"
- Exit code was 0 despite the error message being returned in stdout/stderr

## Concepts
- CLI configuration
- backend configuration
- himalaya

_Importance: 2 · Confidence: 1_
