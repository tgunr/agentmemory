---
type: CommandRun
title: Inspected API key environment variables via terminal
description: Check for presence of specific and all API_KEY env vars
resource: agentmemory://observation/obs_mxw25f8n_83cd88ee743a
tags: ["environment variables", "API key management", "secret configuration", "commandrun"]
timestamp: 2026-12-20T16:25:57.095368+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to inspect environment variables for API keys and session secrets. It confirmed HERMES_SESSION_KEY is present and identified five _API_KEY variables plus several other KEY-named variables in the environment, useful for verifying secret configuration without exposing values.

## Facts
- Command checked XAI_API_KEY, OLLAMA_API_KEY, HERMES_SESSION_KEY, QDRANT_API_KEY, GOOGLE_MAPS_API_KEY and counted all _API_KEY variables
- HERMES_SESSION_KEY is set (value masked as ***)
- Count of environment variables matching _API_KEY: 5
- Variables containing KEY in name: ABACUS_API_KEY, BRAVE_API_KEY, HERMES_SESSION_KEY, KILO_API_KEY, REDMINE_API_KEY, TERMINAL_SSH_KEY, TYPESAFE_API_KEY
- Command exited with code 0, no error, duration 731ms

## Concepts
- environment variables
- API key management
- secret configuration

_Importance: 4 · Confidence: 1_
