---
type: CommandRun
title: Top 5 processes by memory usage
description: Terminal command ranking processes by resident set size (RSS)
resource: agentmemory://observation/obs_mta2ycy0_214148fb6b0e
tags: ["process memory usage", "resident set size (RSS)", "top processes", "macOS system processes", "commandrun"]
timestamp: 2026-08-26T12:38:41.924224+00:00
source: agentmemory
session_id: 20260826_073709_cfde20
importance: 2
confidence: 1
---
# Summary

A terminal command listed the five processes consuming the most resident memory on the machine. The results show two Python 3.13 processes, an on-device inference service, and macOS system/WebKit processes accounting for the largest memory usage. This provides a quick snapshot for diagnosing memory pressure or resource-heavy workloads.

## Facts
- python3.13 (PID 31753) used 636.3 MB, the highest resident memory in the top five.
- TGOnDeviceInferenceProviderService (PID 88054) used 398.1 MB.
- mediaanalysisd (PID 43056) used 202.3 MB.
- com.apple.WebKit.WebContent (PID 84517) used 202.2 MB.
- python3.13 (PID 78568) used 144.3 MB.
- Command exited with code 0 and no error output.

## Concepts
- process memory usage
- resident set size (RSS)
- top processes
- macOS system processes

_Importance: 2 · Confidence: 1_
