---
type: discovery
title: Inspected kilo-schema2.json Config and AgentConfig schemas
description: Checked additionalProperties and commit_message/retention property definitions
resource: agentmemory://observation/obs_mujtfete_e076ba1cfc5e
tags: ["JSON Schema", "additionalProperties", "schema validation", "discovery"]
timestamp: 2026-09-27T12:49:25.438651+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 4
confidence: 1
---
# Summary

A Python script inspected /tmp/kilo-schema2.json to compare strictness of Config versus AgentConfig. Config is strict (additionalProperties false) while AgentConfig permits unknown keys; commit_message and retention property shapes were also captured.

## Facts
- AgentConfig has no additionalProperties key, so it defaults to true (extra keys allowed)
- Config has additionalProperties set to false (strict schema, no unknown keys)
- commit_message is an object with a single prompt string property; replaces default conventional commits prompt entirely when set
- retention is an object with enabled boolean and maxAgeDays number; machine-wide session retention evaluated by backend

## Concepts
- JSON Schema
- additionalProperties
- schema validation

## Files
- `/tmp/kilo-schema2.json`

_Importance: 4 · Confidence: 1_
