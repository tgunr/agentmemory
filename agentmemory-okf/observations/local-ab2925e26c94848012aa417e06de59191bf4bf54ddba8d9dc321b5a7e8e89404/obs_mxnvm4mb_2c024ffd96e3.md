---
type: CommandRun
title: List email envelopes using himalaya
description: Executing himalaya CLI to fetch recent email metadata
resource: agentmemory://observation/obs_mxnvm4mb_2c024ffd96e3
tags: ["himalaya CLI", "email envelope", "JSON output", "CLI automation", "commandrun"]
timestamp: 2026-12-14T23:00:49.763346+00:00
source: agentmemory
session_id: local-ab2925e26c94848012aa417e06de59191bf4bf54ddba8d9dc321b5a7e8e89404
importance: 3
confidence: 1
---
# Summary

The user executed terminal commands to list the most recent email envelopes from both 'default' and 'gmail' accounts using the himalaya CLI. This provides a snapshot of recent email activity and metadata for further processing or inspection.

## Facts
- Command used: himalaya envelope list --account default --page-size 10 --json
- Command used: himalaya envelope list --account gmail --page-size 10 --json
- Retrieved recent emails including subjects like "5 Bizarre Hybrid Animals That Actually Exist" and "Hundreds of papers use random numbers"
- Output format is JSON containing envelope IDs, message-IDs, subjects, from/to addresses, and dates

## Concepts
- himalaya CLI
- email envelope
- JSON output
- CLI automation

## Files
- `/tmp/him-err.txt`
- `/tmp/him-err2.txt`

_Importance: 3 · Confidence: 1_
