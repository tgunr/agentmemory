---
type: FileRead
title: Read decider registry module
description: src/freefall/decide/__init__.py via sed
resource: agentmemory://observation/obs_mxw2qxaj_6ca484c817d6
tags: ["decider registry", "provider specification", "dynamic imports", "Decider pattern", "fileread"]
timestamp: 2026-12-20T16:42:40.267211+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

Read the first 90 lines of the decider registry module to understand how provider specs are resolved to concrete Decider implementations. The module uses a string-to-module mapping and dynamic importlib loading to instantiate deciders, supporting multiple LLM backends plus local heuristics.

## Facts
- DECIDERS dict maps spec strings (local, heuristic, none, fake, openai, gemini-decision, gemini, structured, jev, typesafe, nemotron) to module names
- get_decider() splits the spec via split_spec, looks up the module, imports it dynamically with importlib, and instantiates the Decider class via instantiate()
- Supported providers: local offline heuristics (default), OpenAI Decisions API, Google Gemini Decisions API, structured JSON answers from any provider, TypeSafe Jev, NVIDIA Nemotron 3.5 Decision
- Module exports: get_decider, Answer, Decider, Question, DECIDERS

## Concepts
- decider registry
- provider specification
- dynamic imports
- Decider pattern

## Files
- `src/freefall/decide/__init__.py`

_Importance: 5 · Confidence: 1_
