---
type: CommandRun
title: Inspect OpenWarp settings TOML model providers
description: Read model entries and locate provider block boundaries in settings.toml
resource: agentmemory://observation/obs_mucjy8gl_b9b358f9433d
tags: ["TOML configuration", "AI provider models", "OpenWarp settings", "commandrun"]
timestamp: 2026-09-22T10:49:44.271599+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

A terminal command read specific lines of the OpenWarp settings TOML file and grepped for provider block delimiters. The output revealed AI model provider configurations including context windows, output token limits, and capability flags, plus identified the line numbers where provider blocks begin and end for further structural parsing.

## Facts
- File inspected: /Users/davec/.openwarp/settings.toml
- Lines 3775-3800 show TOML model entries with fields: audio, context_window, id, image, max_output_tokens, name, pdf, tool_call, reasoning
- Models visible: inference-net/schematron-v2-turbo (context_window 128000, max_output_tokens 8192), kilo-auto/efficient (context_window 1000000, image true, pdf true, reasoning true), kwaipilot/kat-coder-pro-v2.5 (context_window 262144, max_output_tokens 235929)
- Provider block boundaries found at lines: 69, 4619 (end), 4620, 4716 (end), 4717, 5203
- Command exit code: 0, no error

## Concepts
- TOML configuration
- AI provider models
- OpenWarp settings

## Files
- `/Users/davec/.openwarp/settings.toml`

_Importance: 4 · Confidence: 1_
