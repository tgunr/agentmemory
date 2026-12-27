---
type: CommandRun
title: Inspect platforms config and PlatformConfig.from_dict implementation
description: Ran grep on config.yaml and viewed config.py lines 547-590
resource: agentmemory://observation/obs_mxyill77_74b0f8a87d9d
tags: ["PlatformConfig deserialization", "configuration coalescing", "hermes gateway config", "commandrun"]
timestamp: 2026-12-22T09:41:57.523908+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the platforms configuration entry and the PlatformConfig.from_dict deserialization logic. This matters because it reveals how Hermes coalesces platform settings written at the top level versus under an extra dict, preventing user settings from being silently dropped.

## Facts
- grep found "platforms:" at line 777 of /home/davec/.hermes/config.yaml (rc=0)
- Viewed PlatformConfig.from_dict in /home/davec/.hermes/hermes-agent/gateway/config.py lines 547-590
- from_dict promotes every non-typed top-level key into extra so neither spelling is silently dropped (issue #10206); explicit extra wins on clash
- toplevel_or_extra helper prefers data value over extra when value is not None
- Defaults: gateway_restart_notification=True, typing_indicator=True; typing_status_text is string passthrough
- Streaming constants below: DEFAULT_STREAMING_EDIT_INTERVAL=0.8, DEFAULT_STREAMING_BUFFER_THRESHOLD=24, DEFAULT_STREAMING_CURSOR=" ▉"

## Concepts
- PlatformConfig deserialization
- configuration coalescing
- hermes gateway config

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/hermes-agent/gateway/config.py`

_Importance: 5 · Confidence: 1_
