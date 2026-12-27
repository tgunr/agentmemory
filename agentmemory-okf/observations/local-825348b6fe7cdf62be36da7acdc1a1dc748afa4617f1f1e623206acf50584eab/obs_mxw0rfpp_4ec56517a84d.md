---
type: CommandRun
title: Grep search for openai-compatible references across codebase
description: Searched Python, Markdown, Swift, and Rust files for openai-compatible usage
resource: agentmemory://observation/obs_mxw0rfpp_4ec56517a84d
tags: ["openai-compatible", "vendor configuration", "environment variables", "provider detection", "is_ollama", "commandrun"]
timestamp: 2026-12-20T15:47:04.909287+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A recursive case-insensitive grep was executed to find all references to "openai-compatible" across Rust, Swift, Python, and Markdown files. The search returned matches in disclosure documentation, vendor name mappings, Swift disclosure logic, and multiple Python test files covering API key handling, provider selection, and Ollama detection. This establishes where the openai-compatible vendor integration is implemented and tested throughout the codebase.

## Facts
- Command: grep -rn -i "openai-compatible|openai_compatible|OPENAI_COMPATIBLE" --include=*.py --include=*.md --include=*.swift --include=*.rs . | head -40
- Exit status: ok, duration: 2320ms, no error
- Key files containing references: clients/core/src/disclosure.rs, clients/windows/README.md, app/Tests/FreefallCoreTests/KeyCheckTests.swift, app/Sources/FreefallApp/AppState+FirstModel.swift, app/Sources/FreefallCore/Disclosure.swift
- Test files referencing openai-compatible: tests/test_redact.py, tests/test_providers_plus.py, tests/test_providers.py, tests/test_voice_missing_key.py
- Environment variables observed: OPENAI_COMPATIBLE_API_KEY, FREEFALL_OPENAI_COMPATIBLE_BASE_URL
- Vendor string "openai-compatible" used in Disclosure.swift vendor name mapping and disclosure.rs match arms
- is_ollama() function tested with openai-compatible vendor and various base URLs (localhost:11434, 127.0.0.1:11434, example.com:11434)
- Test cases cover reasoning effort reaching openai-compatible servers with model specs like "openai-compatible:Qwen3.8-Flash-Next-MLX-4bit"

## Concepts
- openai-compatible
- vendor configuration
- environment variables
- provider detection
- is_ollama

## Files
- `clients/core/src/disclosure.rs`
- `clients/windows/README.md`
- `app/Tests/FreefallCoreTests/KeyCheckTests.swift`
- `app/Sources/FreefallApp/AppState+FirstModel.swift`
- `app/Sources/FreefallCore/Disclosure.swift`
- `tests/test_redact.py`
- `tests/test_providers_plus.py`
- `tests/test_providers.py`
- `tests/test_voice_missing_key.py`

_Importance: 5 · Confidence: 1_
