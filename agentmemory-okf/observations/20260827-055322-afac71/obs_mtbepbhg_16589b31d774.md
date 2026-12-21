---
type: CommandRun
title: Check macOS RAM pressure via vm_stat; Python parse script failed
description: Ad-hoc memory diagnostics on macOS (Apple Silicon, 16KB pages)
resource: agentmemory://observation/obs_mtbepbhg_16589b31d774
tags: ["vm_stat", "macOS memory pressure", "virtual memory page size", "Apple Silicon 16KB pages", "Python subprocess parsing", "shell diagnostics", "commandrun"]
timestamp: 2026-08-27T10:55:21.694376+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 3
confidence: 1
---
# Summary

The agent inspected macOS memory pressure with vm_stat to gauge available RAM. The raw output succeeded and shows a machine with 16KB pages and roughly 1.5 GB active plus 1.3 GB inactive, but the inline Python summary crashed on the header line and used a wrong hardcoded 4096 page size. Any follow-up script should skip lines that lack a numeric value and derive page size from the header (or use sysconf/hw.pagesize).

## Facts
- vm_stat reports page size of 16384 bytes (Apple Silicon), not 4096.
- Pages free: 5001; Pages active: 90399; Pages inactive: 80592; Pages speculative: 8005; Pages throttled: 0.
- At 16KB pages, free+speculative ≈ 13006 pages ≈ 213 MB; active ≈ 1.48 GB; inactive ≈ 1.32 GB.
- Inline Python helper raised ValueError: invalid literal for int() with base 10: '(page size of 16384 bytes)' — the vm_stat header line contains a colon and was parsed as a key/value.
- Helper also hardcodes page=4096, which would under-report memory by 4x on this machine.
- Command exit_code was 0 despite the Python traceback (pipeline/head masked the failure).

## Concepts
- vm_stat
- macOS memory pressure
- virtual memory page size
- Apple Silicon 16KB pages
- Python subprocess parsing
- shell diagnostics

_Importance: 3 · Confidence: 1_
