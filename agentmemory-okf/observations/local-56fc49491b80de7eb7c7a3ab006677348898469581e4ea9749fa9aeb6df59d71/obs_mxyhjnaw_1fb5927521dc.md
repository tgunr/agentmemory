---
type: CommandRun
title: Inspected Hermes configuration and API key files
description: execute_code probed ~/.hermes/.env, auth.json, and hermes CLI help
resource: agentmemory://observation/obs_mxyhjnaw_1fb5927521dc
tags: ["API key management", "environment variables", "credential storage", "Hermes CLI", "commandrun"]
timestamp: 2026-12-22T09:12:27.320110+00:00
source: agentmemory
session_id: local-56fc49491b80de7eb7c7a3ab006677348898469581e4ea9749fa9aeb6df59d71
importance: 6
confidence: 1
---
# Summary

An execute_code call ran shell commands via hermes_tools.terminal to list Hermes env files, grep for API key references in ~/.hermes/.env and config.yaml, inspect auth.json keys, and display hermes --help filtered for key/auth. The output revealed a populated .env with numerous masked provider API keys, several timestamped .env backups, an empty .env.lock, and the hermes CLI with auth and provider management subcommands. This matters because it surfaces where provider credentials are stored and how they are managed locally.

## Facts
- ~/.hermes/.env exists with mode -rw-------, owned by davec, 26011 bytes, modified Dec 16 10:48
- Multiple .env.bak files exist in ~/.hermes, all mode -rw-------, dated Dec 15 or earlier
- ~/.hermes/.env.lock exists, empty, mode -rw-rw-r--, modified Dec 21 15:41
- ~/.hermes/.env contains many commented and active API key entries including OPENROUTER_API_KEY, GEMINI_API_KEY, KILO_API_KEY, KILOCODE_API_KEY, BRAVE_API_KEY, OPENAI_API_KEY, ELEVENLABS_API_KEY, TYPESAFE_API_KEY, and others; values masked with ***
- auth.json top-level keys: version, providers, credential_pool, updated_at, active_provider, suppressed_sources
- hermes CLI located at /home/davec/.hermes/hermes-agent/.hermes/bin/hermes; subcommands include proxy, lsp, setup, logout, auth, status, pause, pairing, skills, bundles
- Command duration was 8213 ms, status ok, no error

## Concepts
- API key management
- environment variables
- credential storage
- Hermes CLI

## Files
- `/home/davec/.hermes/.env`
- `/home/davec/.hermes/auth.json`
- `/home/davec/.hermes/hermes-agent/.hermes/bin/hermes`

_Importance: 6 · Confidence: 1_
