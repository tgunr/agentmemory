---
type: CommandRun
title: Himalaya envelope list failed on unexpected date argument
description: Terminal command attempted to list mail envelopes for 2026-12-21 via himalaya
resource: agentmemory://observation/obs_mxxfm38f_295d8e14c7f1
tags: ["himalaya CLI", "email envelope listing", "CLI argument validation", "shell pipeline exit status", "commandrun"]
timestamp: 2026-12-21T15:30:35.871681+00:00
source: agentmemory
session_id: local-fc89f24cc7848ea4794a76c0547378cbac69fd9d9cb3ee6f213e3f8712e53bbc
importance: 2
confidence: 1
---
# Summary

A terminal command attempted to list mail envelopes for 2026-12-21 with page size 5 using the default himalaya account. The himalaya CLI rejected the 'date' argument with an unexpected-argument error and printed its usage. No envelope data was returned, and the pipeline's EXIT=0 should not be treated as confirmation that himalaya succeeded.

## Facts
- Ran from /tmp using /opt/homebrew/bin/himalaya with command: himalaya envelope list --account default date 2026-12-21 --page-size 5, stderr redirected to stdout, then piped to head -20.
- Himalaya returned: error: unexpected argument 'date' found, with usage: himalaya envelope list [OPTIONS].
- The tool reported status ok and exit_code 0, and output included EXIT=0; because the command was piped to head, this likely reflects the pipeline/head status rather than confirming himalaya succeeded.
- No email or envelope data was returned; only the error and usage text were produced.

## Concepts
- himalaya CLI
- email envelope listing
- CLI argument validation
- shell pipeline exit status

_Importance: 2 · Confidence: 1_
