---
type: CommandRun
title: Checked Hermes dump env config and existing dump reasons
description: Ran grep on ~/.hermes/.env and counted reasons in request dump JSON files
resource: agentmemory://observation/obs_muqiyenh_661b2ccd9de8
tags: ["Hermes request dumping", "retry logic", "environment configuration", "commandrun"]
timestamp: 2026-10-02T05:30:39.147255+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

Investigated Hermes request dump configuration by checking for the HERMES_DUMP_REQUESTS environment variable in ~/.hermes/.env and analyzing existing dump files. The variable is not configured, and the 145 existing dumps are split between retry exhaustion (81) and non-retryable client errors (64), indicating these are the dominant dump triggers.

## Facts
- HERMES_DUMP_REQUESTS is not set in ~/.hermes/.env (grep count returned 0)
- Existing request dumps in ~/.hermes/sessions/request_dump_*.json show two reasons: max_retries_exhausted (81) and non_retryable_client_error (64)
- Command exit code was 0 with no errors

## Concepts
- Hermes request dumping
- retry logic
- environment configuration

## Files
- `~/.hermes/.env`
- `~/.hermes/sessions/request_dump_*.json`

_Importance: 5 · Confidence: 1_
