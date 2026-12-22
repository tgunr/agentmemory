---
type: Search
title: Hermes Agent installation and model registry search results
description: web_search for "uplauncher hermes model registry install"
resource: agentmemory://observation/obs_mt9wgk9q_a7a9601078f6
tags: ["Hermes Agent installation", "Hermes model registry", "hermes config set model.default", "hermes setup --portal", "NOUS RESEARCH", "search"]
timestamp: 2026-08-26T09:36:53.917032+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

A web search returned five results about Hermes Agent installation and configuration. Key details include the install directory ~/.hermes/, the supported platforms, the portal login command hermes setup --portal, and the distinction between session-only /model changes and persistent hermes config set model.default commands.

## Facts
- Hermes Agent is by NOUS RESEARCH; full install reference is hermes-agent.nousresearch.com/docs/getting-started/installation
- All Hermes data lives under ~/.hermes/
- Supported platforms: Linux, macOS, WSL2, native Windows, Android via Termux
- Use hermes model to interactively choose a model; hermes setup --portal logs in and sets Nous as provider on fresh install
- Nous Portal provides 300+ models under one subscription
- /model changes are session-only; persistent changes require hermes config set model.default <model>
- CLI help via hermes --help; session help via /help; health check via hermes doctor

## Concepts
- Hermes Agent installation
- Hermes model registry
- hermes config set model.default
- hermes setup --portal
- NOUS RESEARCH

## Files
- `~/.hermes/`

_Importance: 3 · Confidence: 1_
