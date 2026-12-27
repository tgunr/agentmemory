---
type: CommandRun
title: OKF nightly pipeline check reported zero conversions
description: Terminal check after a 120-second sleep of OKF indexing processes and nightly log tail
resource: agentmemory://observation/obs_mxu7pmo2_bc4db2a8255d
tags: ["OKF data pipeline", "nightly indexing", "ChatGPT export import", "process check with pgrep", "commandrun"]
timestamp: 2026-12-19T09:26:05.570747+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 3
confidence: 1
---
# Summary

A terminal diagnostic waited two minutes, confirmed two OKF-related processes were running, and inspected the nightly log. The run produced no converted or bundled documents because the expected ChatGPT export source directories were not found, making this an important signal for a missing or mislocated input path.

## Facts
- Command slept 120 seconds, then checked processes and tailed the log; total duration was 120485 ms with timeout 180 and exit code 0.
- pgrep found two matching PIDs for okf_to_agentmemory or nightly_okf_index: 2579995 and 2581566.
- nightly.log reported: no source dir found for /tmp/chatgpt-export/User Online Activity and /home/davec/data/okf/raw/chatgpt.
- Pipeline counters were converted=0 empty=0 errors=0 total=0.
- Output was set to /home/davec/data/okf/incoming/abacus, and bundle docs written was 0 to /home/davec/data/okf/bundle.

## Concepts
- OKF data pipeline
- nightly indexing
- ChatGPT export import
- process check with pgrep

## Files
- `/home/davec/data/okf/nightly.log`
- `/home/davec/data/okf/incoming/abacus`
- `/home/davec/data/okf/bundle`
- `/home/davec/data/okf/raw/chatgpt`
- `/tmp/chatgpt-export/User Online Activity`

_Importance: 3 · Confidence: 1_
