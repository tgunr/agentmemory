---
type: CommandRun
title: Inspected kilo ProviderConfig schema and ~/.config/kilo directory
description: python3 json inspection plus directory listing
resource: agentmemory://observation/obs_mujtbvdh_9b79115e0db8
tags: ["JSON schema", "ProviderConfig", "kilo configuration", "commandrun"]
timestamp: 2026-09-27T12:46:40.274392+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 5
confidence: 1
---
# Summary

Ran a python3 one-liner to dump ProviderConfig keys and the models subschema from /tmp/kilo-schema2.json, then listed ~/.config/kilo/. The schema shows models are keyed objects with capability flags (reasoning, tool_call, temperature) and an interleaved field supporting multiple string forms or objects. The config dir holds both kilo.json and kilo.jsonc alongside opencode, agents, command, and plugins subdirectories.

## Facts
- ProviderConfig properties: api, name, env, id, npm, whitelist, blacklist, options, models
- models property is an object with additionalProperties; each model has id, name, family, release_date, attachment, reasoning, temperature, tool_call, interleaved
- interleaved accepts boolean, string enum (reasoning/reasoning_content/reasoning_text), string, or object
- ~/.config/kilo/ contains kilo.jsonc (26115 bytes, modified Sep 27), kilo.json, opencode/, agents/, command/, plugins/, node_modules/

## Concepts
- JSON schema
- ProviderConfig
- kilo configuration

## Files
- `/tmp/kilo-schema2.json`
- `~/.config/kilo/`

_Importance: 5 · Confidence: 1_
