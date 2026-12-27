---
type: CommandRun
title: Himalaya envelope list failed on unsupported -o json flag
description: Terminal command attempted to list Gmail mailboxes via himalaya and JSON output was rejected
resource: agentmemory://observation/obs_mxzp21sm_02a5157e8d46
tags: ["himalaya CLI", "email envelope listing", "CLI argument validation error", "pipeline exit status masking", "commandrun"]
timestamp: 2026-12-23T05:30:29.398586+00:00
source: agentmemory
session_id: local-8702d3fcb02bb9954495a9b10df2e55837f0b444c195d2933ac0a034f126532c
importance: 2
confidence: 1
---
# Summary

The terminal command tried to list Gmail envelopes using himalaya but failed because the installed himalaya version does not accept the -o json option. The pipeline’s exit status came from tail rather than himalaya, so the error was embedded in output rather than flagged as a tool error.

## Facts
- Executed /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 60 -o json with stderr redirected to stdout and tail -c 200.
- himalaya returned: error: unexpected argument '-o' found.
- Usage shown was: himalaya envelope list [OPTIONS], with hint to use --help.
- Tool reported status ok and exit_code 0 because the final tail command masked the failure; no JSON envelope data was produced.

## Concepts
- himalaya CLI
- email envelope listing
- CLI argument validation error
- pipeline exit status masking

_Importance: 2 · Confidence: 1_
