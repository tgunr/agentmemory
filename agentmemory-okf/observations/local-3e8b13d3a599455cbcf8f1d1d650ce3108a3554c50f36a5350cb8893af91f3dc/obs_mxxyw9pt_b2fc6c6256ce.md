---
type: CommandRun
title: himalaya envelope list fails with invalid --folder argument
description: Terminal command execution returned usage error from himalaya CLI
resource: agentmemory://observation/obs_mxxyw9pt_b2fc6c6256ce
tags: ["himalaya CLI", "command-line argument validation", "shell pipeline exit codes", "commandrun"]
timestamp: 2026-12-22T00:30:23.537963+00:00
source: agentmemory
session_id: local-3e8b13d3a599455cbcf8f1d1d650ce3108a3554c50f36a5350cb8893af91f3dc
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes using the himalaya CLI with a --folder INBOX flag, but the envelope list subcommand does not support that argument and only accepts --account <NAME>. The shell pipeline returned exit code 0 because the error output was piped to head, which may hide the failure from callers. This indicates a mismatch between the expected himalaya CLI interface and the actual command syntax.

## Facts
- Command executed: cd ~ && /opt/homebrew/bin/himalaya envelope list --account default --folder INBOX --page-size 45 2&>1 | head -60
- himalaya CLI returned error: unexpected argument '--folder' found
- Usage shows himalaya envelope list only accepts --account <NAME>
- Pipeline exit code was 0 because output was piped through head, masking the CLI failure
- Command duration was 261 ms

## Concepts
- himalaya CLI
- command-line argument validation
- shell pipeline exit codes

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
