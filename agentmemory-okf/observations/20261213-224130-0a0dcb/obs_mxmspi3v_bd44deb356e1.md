---
type: CommandRun
title: Kilo AI API authentication test fails with 401 INVALID_TOKEN
description: Terminal command tested two models using OPENAI_API_KEY from ~/.agentmemory/.env
resource: agentmemory://observation/obs_mxmspi3v_bd44deb356e1
tags: ["API authentication", "Bearer token", "HTTP 401", "cURL REST API testing", "commandrun"]
timestamp: 2026-12-14T04:51:42.187509+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to validate the Kilo AI API key stored in ~/.agentmemory/.env by calling the chat completions endpoint for two models. Both requests failed with HTTP 401 INVALID_TOKEN, indicating the stored authentication token is expired or incorrect and the user needs to sign in again. The command itself completed successfully with exit code 0.

## Facts
- Command read OPENAI_API_KEY from ~/.agentmemory/.env; key length reported as 311 characters
- Tested models kilo-auto/small and kilo-auto/balanced against https://api.kilo.ai/api/gateway/v1/chat/completions
- Both requests returned HTTP 401 with error code INVALID_TOKEN and message "Your authentication token is invalid. Please sign in again."
- Command exit code was 0; each curl request used a 60s max timeout

## Concepts
- API authentication
- Bearer token
- HTTP 401
- cURL REST API testing

## Files
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
