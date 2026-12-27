---
type: Observation
title: Viewed service-debugging skill documentation
description: skill_view tool invoked for name: service-debugging
resource: agentmemory://observation/obs_muop771l_022cde2ae309
tags: ["service debugging", "launchd", "systemd", "endpoint isolation", "native module ABI", "observation"]
timestamp: 2026-09-30T22:49:54.534673+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 4
confidence: 1
---
# Summary

The skill_view tool retrieved the full markdown content of the service-debugging skill, which provides a methodology for debugging long-running local daemons under launchd or systemd where specific endpoints fail despite the service appearing up. It emphasizes checking the actual worker runtime binary versus the shell runtime, rebuilding native modules against the correct ABI, and isolating failures by testing endpoint spread with minimal payloads before restarting or rebuilding.

## Facts
- Skill name: service-debugging
- Description: Debug local daemons with selective endpoint failures.
- Tags: debugging, services, daemons, runtime, launchd, systemd, local-server, endpoint-isolation
- Related skill: systematic-debugging
- Platforms: linux, macos
- Version: 1.0.0, author: Hermes Agent, license: MIT
- Content covers Phase 1 (verify running process runtime vs shell runtime), Phase 2 (isolate failing boundary via endpoint spread with minimal payloads), and truncated Phase 3

## Concepts
- service debugging
- launchd
- systemd
- endpoint isolation
- native module ABI

## Files
- `skill://service-debugging`

_Importance: 4 · Confidence: 1_
