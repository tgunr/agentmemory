---
type: Error
title: Himalaya CLI rejected `-o json` flag on envelope list
description: Mail listing command failed with exit code 2 due to unsupported option
resource: agentmemory://observation/obs_mx7mh4rk_cf79ef1519c8
tags: ["himalaya CLI", "envelope list", "CLI argument parsing error", "cron job failure", "email listing", "output format flag", "error"]
timestamp: 2026-12-03T14:00:41.312278+00:00
source: agentmemory
session_id: local-53ce79f95b29f79447318570549993ded8bd87b9bb703b69a69569386b322c40
importance: 4
confidence: 1
---
# Summary

A scheduled cron task attempted to list emails with himalaya using the `-o json` output flag, but the CLI rejected the argument as unexpected, returning exit code 2 before any mail was fetched. The `after 2026-12-01` filter and `--account default` were not reached in parsing, so the flag must be removed or replaced with the supported syntax (e.g., a global `--output json` which likely needs to precede the subcommand) to fix the cron job.

## Facts
- Command run: `himalaya envelope list --account default -o json -s 30 after 2026-12-01` (timeout 25s)
- Tool: terminal; exit code 2; duration 70ms
- Error output: "error: unexpected argument '-o' found" followed by "Usage: himalaya envelope list [OPTIONS]"
- The `-o` (output format) flag is not supported in this himalaya version's `envelope list` subcommand
- Invoked from a scheduled cron task (task_id `cron:a9b330e497a5:5c158f71fbaf4ce6a73f344b45c02319`), so the recurring job is currently broken

## Concepts
- himalaya CLI
- envelope list
- CLI argument parsing error
- cron job failure
- email listing
- output format flag

_Importance: 4 · Confidence: 1_
