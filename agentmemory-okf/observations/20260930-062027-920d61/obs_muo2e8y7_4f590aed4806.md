---
type: CommandRun
title: Inspected Hermes CLI config and moa presets
description: Ran hermes config set --help and hermes config get moa
resource: agentmemory://observation/obs_muo2e8y7_4f590aed4806
tags: ["Hermes CLI", "configuration presets", "model routing with reference and aggregator models", "CLI config set and get", "commandrun"]
timestamp: 2026-09-30T12:11:32.428188+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the Hermes CLI config-set options and the current moa configuration. It showed that the default preset is free-mix, with multiple reference and aggregator models across providers and an inactive all-free-cloud preset. The command succeeded, but the config output was truncated by head -50.

## Facts
- The terminal command exited with code 0.
- hermes config set usage is hermes config set [-h] [--force] [key] [value]; key and value are positional, and --force writes keys the running version does not recognize. An unknown path under a known section is otherwise refused, and an unknown top-level key is written with a notice.
- The help output was limited to the first 30 lines by head -30.
- hermes config get moa showed default_preset: free-mix, active_preset: empty string, save_traces: false, trace_dir: empty string, and privacy_filter: empty string.
- Preset default is enabled: true with reference models openai-codex/gpt-5.5 and openrouter/deepseek/deepseek-v4-pro, aggregator openrouter/anthropic/claude-opus-4.8, degraded_reference_policy: loud, and fanout: user_turn.
- Preset free-mix is enabled: true with reference models nous/stepfun/step-3.7-flash:free, nous/meituan/longcat-2.0:free, and kilocode/kilo-auto/free; aggregator kilocode/kilo-auto/free; degraded_reference_policy: loud; max_tokens: 4096; reference_max_tokens: 600; and fanout: user_turn.
- Preset all-free-cloud is enabled: false with reference models nous/tencent/hy3:free and kilocode/poolside/laguna-s-2.1:free, and aggregator provider kilocode; the captured output ended before any aggregator model was shown.
- The config output was limited to the first 50 lines by head -50, so later settings may be missing.

## Concepts
- Hermes CLI
- configuration presets
- model routing with reference and aggregator models
- CLI config set and get

_Importance: 3 · Confidence: 1_
