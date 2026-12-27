---
type: CommandRun
title: himalaya email search query parse failure
description: Terminal command to search emails after 2026-12-22 failed to parse sort and pagination arguments
resource: agentmemory://observation/obs_my1f7fdc_0437e1fe5064
tags: ["himalaya CLI", "email search query parsing", "shell pipeline exit code masking", "commandrun"]
timestamp: 2026-12-24T10:30:16.464414+00:00
source: agentmemory
session_id: local-693508d7b92c95c874e956fb1a053e9fe1a907a902fe33277fc49a76f523e3a3
importance: 4
confidence: 1
---
# Summary

A terminal invocation of himalaya to list emails after 2026-12-22 failed because the CLI query parser rejected `date desc --page-size 60`, expecting sorter names separated by spaces rather than mixed flags. Although himalaya emitted a parse error, the shell pipeline returned exit code 0 since tail succeeded, hiding the failure from the caller.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default after 2026-12-22 order by date desc --page-size 60 2>&1 | tail -60
- himalaya error: cannot parse search emails query `date desc --page-size 60`
- Parser expected space between sorters `date`, `from`, `to`, or `subject` but found `-`
- Shell exit_code was 0 because the pipeline exit status came from `tail`, masking himalaya's failure
- Command duration: 820 ms; task_id: cron:4146a8cc1cca:4c2a56bcdb0946389ef3461d8b83602c

## Concepts
- himalaya CLI
- email search query parsing
- shell pipeline exit code masking

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
