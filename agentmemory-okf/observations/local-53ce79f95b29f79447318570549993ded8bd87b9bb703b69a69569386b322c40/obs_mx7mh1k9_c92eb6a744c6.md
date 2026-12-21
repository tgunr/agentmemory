---
type: Error
title: himalaya CLI rejects -o flag with exit code 2
description: Email listing command fails on invalid argument
resource: agentmemory://observation/obs_mx7mh1k9_c92eb6a744c6
tags: ["himalaya CLI", "CLI argument parsing error", "email envelope listing", "cron scheduled task", "exit code 2", "error"]
timestamp: 2026-12-03T14:00:37.161321+00:00
source: agentmemory
session_id: local-53ce79f95b29f79447318570549993ded8bd87b9bb703b69a69569386b322c40
importance: 4
confidence: 1
---
# Summary

The himalaya CLI command intended to list up to 30 email envelopes received after 2026-12-01 failed immediately because the `-o` option placed before the subcommand is not supported in this installed version. This matters because the cron task's email-listing step cannot proceed until the correct invocation form (e.g., `--output json` or a subcommand-level flag) is determined.

## Facts
- Command run: himalaya -o json envelope list --account default -s 30 after 2026-12-01
- Failed with exit code 2 after 671 ms
- Error output: "error: unexpected argument '-o' found" followed by usage line "Usage: himalaya [OPTIONS] [COMMAND]"
- The `-o json` output-format flag before the subcommand is not accepted by this himalaya version
- Executed in a cron/scheduled task context (task_id cron:a9b330e497a5) with a 25s timeout
- The trailing filter `after 2026-12-01` and `-s 30` (size/limit) were not reached because argument parsing failed first

## Concepts
- himalaya CLI
- CLI argument parsing error
- email envelope listing
- cron scheduled task
- exit code 2

_Importance: 4 · Confidence: 1_
