---
type: CommandRun
title: himalaya envelope list rejects --folder argument
description: Terminal command failed because himalaya envelope list only accepts --account
resource: agentmemory://observation/obs_mxx964vi_e134f0f0fcb5
tags: ["himalaya CLI", "email envelope listing", "terminal command error", "commandrun"]
timestamp: 2026-12-21T12:30:13.806461+00:00
source: agentmemory
session_id: local-21ae4712d2a1c058a011b9d688af2771c4db4167ff14d5b84db677712c81cb0b
importance: 3
confidence: 1
---
# Summary

A terminal invocation attempted to list Gmail envelopes using the himalaya CLI with an invalid --folder flag. The command errored because himalaya envelope list only supports the --account argument, but the shell pipeline still returned exit code 0. This indicates a mismatch between expected and actual CLI syntax for folder-scoped envelope listing.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail --folder INBOX --page-size 25 2>&1 | head -60
- Error returned: unexpected argument '--folder' found
- Correct usage per CLI: himalaya envelope list --account <NAME>
- Exit code was 0 despite the error message appearing in output
- Command duration was 182 ms

## Concepts
- himalaya CLI
- email envelope listing
- terminal command error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
