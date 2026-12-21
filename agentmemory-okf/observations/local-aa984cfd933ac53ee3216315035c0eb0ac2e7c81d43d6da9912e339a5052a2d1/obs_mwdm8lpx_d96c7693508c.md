---
type: CommandRun
title: himalaya email CLI rejected -o json flag
description: Attempt to list accounts and recent envelopes failed with exit code 2
resource: agentmemory://observation/obs_mwdm8lpx_d96c7693508c
tags: ["himalaya CLI", "email envelope listing", "CLI JSON output flag", "command-line argument error", "commandrun"]
timestamp: 2026-11-12T14:00:58.099533+00:00
source: agentmemory
session_id: local-aa984cfd933ac53ee3216315035c0eb0ac2e7c81d43d6da9912e339a5052a2d1
importance: 3
confidence: 1
---
# Summary

The agent tried to fetch email accounts and recent envelopes in JSON format from the himalaya CLI using a global "-o json" output flag, but this version of himalaya does not accept that option. Both subcommands errored out before producing data. The correct JSON output mechanism (e.g., a per-subcommand flag or "himalaya envelope list --json") must be discovered via --help.

## Facts
- Command run: himalaya -o json account list; himalaya -o json envelope list --account default --page-size 60 'after 2026-11-10'
- The himalaya CLI does NOT support the -o (output format) flag — both invocations failed with "error: unexpected argument '-o' found"
- Exit code: 2; no account or envelope data was returned
- CLI usage hint suggests running himalaya --help; himalaya --version likely needed to determine correct JSON output syntax
- Timeout was 45s

## Concepts
- himalaya CLI
- email envelope listing
- CLI JSON output flag
- command-line argument error

_Importance: 3 · Confidence: 1_
