---
type: CommandRun
title: Himalaya envelope search query parse error
description: Attempted a Gmail search for 'not flag seen' with himalaya envelope search
resource: agentmemory://observation/obs_my00uegr_216bc534a66c
tags: ["Himalaya CLI", "email search query syntax", "shell pipeline exit status", "commandrun"]
timestamp: 2026-12-23T11:00:27.963589+00:00
source: agentmemory
session_id: local-9b16f42e715390098db405a1a4a0a05b918949579abc28e8b7ca5366b7d1e2ce
importance: 3
confidence: 1
---
# Summary

The command tried to find unflagged/unseen Gmail messages using Himalaya, but the search query was rejected by the CLI parser. The failure was not surfaced as an error because the pipeline masked the exit status.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope search 'not flag seen' --account gmail and piped output through head -30.
- Himalaya failed with: cannot parse search emails query `not flag seen --account gmail`.
- Parser highlighted the hyphen in --account and said it found '-' where it expected a space between filters, `and`, `or`, or end of input.
- Tool reported exit_code 0 and no error despite the Himalaya failure, likely because the pipeline ended with head.
- No email search results were returned.

## Concepts
- Himalaya CLI
- email search query syntax
- shell pipeline exit status

_Importance: 3 · Confidence: 1_
