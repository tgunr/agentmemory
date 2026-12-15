---
type: CommandRun
title: Search for logging configuration patterns
description: Grep for logging keywords in source files and binary strings
resource: agentmemory://observation/obs_mxfw30tf_d62ecab22fa4
tags: ["logging configuration", "OpenTelemetry", "telemetry", "RUST_LOG", "otel-log-input", "commandrun"]
timestamp: 2026-12-09T08:51:48.579451+00:00
source: agentmemory
session_id: local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8
importance: 4
confidence: 1
---
# Summary

The user executed a wide-reaching search for logging-related configuration patterns across the codebase and the `iii` binary. This was done to understand how log levels and console output are controlled and to identify telemetry integration points.

## Facts
- Found `logs_console_output` in `src/cli/compose-project.ts` used for sampling/config.
- Binary analysis of `/Users/davec/.local/bin/iii` reveals numerous telemetry-related strings: `RUST_LOG`, `OtelLogInput`, `severity_min`, `service.name`, `span_id`, and `traceparent`.
- The application appears to use OpenTelemetry (OTel) for tracing and logging.

## Concepts
- logging configuration
- OpenTelemetry
- telemetry
- RUST_LOG
- otel-log-input

## Files
- `src/cli/compose-project.ts`
- `/Users/davec/.local/bin/iii`

_Importance: 4 · Confidence: 1_
