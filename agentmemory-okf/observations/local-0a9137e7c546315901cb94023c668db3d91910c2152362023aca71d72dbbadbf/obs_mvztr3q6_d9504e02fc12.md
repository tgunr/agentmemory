---
type: Search
title: skills_list enumerated available agent skills
description: post_tool_call hook returned a truncated list of skills
resource: agentmemory://observation/obs_mvztr3q6_d9504e02fc12
tags: ["skills_list", "agent skill registry", "search"]
timestamp: 2026-11-02T22:22:32.079877+00:00
source: agentmemory
session_id: local-0a9137e7c546315901cb94023c668db3d91910c2152362023aca71d72dbbadbf
importance: 2
confidence: 1
---
# Summary

The skills_list tool was invoked to enumerate available agent skills. It returned a broad catalog spanning Cloudflare Workers/Durable Objects, Apple macOS local integrations, 3D printing/G-code utilities, Hermes agent tooling, and miscellaneous helpers, but the response was truncated before completion.

## Facts
- Tool skills_list called with empty input {} returned success: true
- Listed skills include: api-key-testing, cloudflare-one-migrations, diy, durable-objects, dxf-colorize, gcode-resume, gcode-stacked-prints, hermes-multi-machine-sync, hermes-slash-command-dispatch, name-assistant, openwarp-providers, project-name-master, sandbox-migrate-to-next, slicer-automation, terminal-tool-selection, texas-landlord-tenant, z-diag-probe
- Apple-category skills: apple-mail, apple-notes, macos-computer-use, macos-integrations
- agentmemory-hermes-integration skill visible but description truncated
- Output was truncated mid-response; full skill list not captured

## Concepts
- skills_list
- agent skill registry

_Importance: 2 · Confidence: 1_
