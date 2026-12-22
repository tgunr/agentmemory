---
type: CommandRun
title: Himalaya email search query parse error
description: CLI flag --page-size incorrectly placed inside quoted search query
resource: agentmemory://observation/obs_mxwd19fm_5a5bb9bb3656
tags: ["CLI argument parsing", "himalaya email client", "shell quoting", "commandrun"]
timestamp: 2026-12-20T21:30:38.722934+00:00
source: agentmemory
session_id: local-a74b66845761bfc2591497f20a1d821ae7b973123fd4429a8e74607357e4c091
importance: 3
confidence: 1
---
# Summary

A himalaya email search command failed because the --page-size CLI flag was placed inside the quoted search query string instead of as a separate argument. The himalaya query parser rejected the dash-prefixed token, producing a parse error. The shell pipeline still returned exit code 0.

## Facts
- Tool used: terminal with command /opt/homebrew/bin/himalaya envelope search --account default "after 2026-12-18" --page-size 40 2&>1 | tail -45
- Error: himalaya cannot parse `--page-size 40` as part of the quoted search query string `after 2026-12-18 --page-size 40`
- Parse error: found '-' expected space between filters, `and`, `or`, or end of input at query position 1:18
- Shell exit code was 0 despite himalaya error because the pipeline completed
- The --page-size flag must be passed as a separate CLI argument, not inside the quoted query

## Concepts
- CLI argument parsing
- himalaya email client
- shell quoting

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
