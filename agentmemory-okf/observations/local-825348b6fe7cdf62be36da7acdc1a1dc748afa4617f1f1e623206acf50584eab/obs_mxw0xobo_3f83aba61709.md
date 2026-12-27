---
type: file_edit
title: Add Kilo to providers that never send reasoning_effort
description: Comment update in config.py reasoning_effort field documentation
resource: agentmemory://observation/obs_mxw0xobo_3f83aba61709
tags: ["reasoning_effort", "provider configuration", "OpenAI-compatible servers", "file_edit"]
timestamp: 2026-12-20T15:51:56.004903+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 2
confidence: 1
---
# Summary

A one-line comment edit in the freefall config.py file documenting that the Kilo provider (in addition to OpenRouter, DeepSeek, and Vercel) never sends the reasoning_effort parameter. This keeps the configuration documentation consistent with supported providers.

## Facts
- File edited: /Users/davec/Work/freefall/src/freefall/config.py
- Line ~285: comment updated to include "Kilo" alongside OpenRouter, DeepSeek, and Vercel as providers that never send reasoning_effort
- Old text: "not sent. OpenRouter, DeepSeek and Vercel never send it."
- New text: "not sent. OpenRouter, DeepSeek, Vercel and Kilo never send it."

## Concepts
- reasoning_effort
- provider configuration
- OpenAI-compatible servers

## Files
- `/Users/davec/Work/freefall/src/freefall/config.py`

_Importance: 2 · Confidence: 1_
