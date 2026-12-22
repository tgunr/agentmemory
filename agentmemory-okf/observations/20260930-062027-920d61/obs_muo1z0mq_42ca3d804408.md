---
type: CommandRun
title: Inspected API keys, Hermes MOA presets, and cron jobs
description: Post-tool-call terminal diagnostics on environment and scheduled tasks
resource: agentmemory://observation/obs_muo1z0mq_42ca3d804408
tags: ["environment variables", "Mixture of Agents presets", "cron jobs", "scheduled tasks", "OpenRouter", "LLM model routing", "commandrun"]
timestamp: 2026-09-30T11:59:41.805815+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

Ran a terminal diagnostic to list API key variable names, Hermes MOA (Mixture of Agents) presets with their model configurations, and active cron jobs. No secret values were exposed. The output reveals multiple LLM presets including free-tier options and two scheduled maintenance jobs, one auditing unfinished sessions nightly and another mirroring agent memory.

## Facts
- API key env var names (values withheld): ABACUS_API_KEY, BRAVE_API_KEY, KILO_API_KEY, REDMINE_API_KEY
- Hermes MOA default preset references: openai-codex:gpt-5.5, openrouter:deepseek/deepseek-v4-pro; aggregator: openrouter:anthropic/claude-opus-4.8
- Hermes MOA free-mix preset references: nous:stepfun/step-3.7-flash:free, nous:meituan/longcat-2.0:free, kilocode:kilo-auto/free; aggregator: kilocode:kilo-auto/free
- Hermes MOA all-free-cloud preset references: nous:tencent/hy3:free, kilocode:poolside/laguna-s-2.1:free; aggregator: kilocode:stepfun/step-3.7-flash:free
- Active cron job 6be6f050b670: Daily Unfinished-Session Audit, schedule 0 2 * * *, last run 2026-09-30T02:00:51-05:00 ok
- Active cron job 9dfd463ca7d0: agentmemory-okf-mirror, schedule 0 3 * * *

## Concepts
- environment variables
- Mixture of Agents presets
- cron jobs
- scheduled tasks
- OpenRouter
- LLM model routing

## Files
- `~/.hermes/cron/`

_Importance: 5 · Confidence: 1_
