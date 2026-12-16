---
type: CommandRun
title: List Himalaya Envelopes
description: Retrieving recent messages via himalaya CLI
resource: agentmemory://observation/obs_mtf3v0v1_333ede3944d0
tags: ["CLI automation", "himalaya envelope", "retry logic", "commandrun"]
timestamp: 2026-08-30T01:02:56.792862+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_200010
importance: 3
confidence: 1
---
# Summary

The agent executed a shell script to list recent envelopes using the himalaya CLI, including a retry mechanism for a known "missing required UNSEEN" bug. The command successfully retrieved 9 recent envelopes, including notifications about hermes-agent E2E failures.

## Facts
- Command used: himalaya envelope list --account default
- Filter: messages after 2026-08-28
- Found 9 data rows in the envelope table
- Output captured to /tmp/hermes-env-after0828.txt

## Concepts
- CLI automation
- himalaya envelope
- retry logic

## Files
- `/tmp/hermes-env-after0828.txt`

_Importance: 3 · Confidence: 1_
