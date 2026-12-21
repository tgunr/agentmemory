---
type: CommandRun
title: Grep kilo references in Hermes env and config
description: Searched ~/.hermes/.env and ~/.hermes/config.yaml for 'kilo' with secrets truncated
resource: agentmemory://observation/obs_mxmspqtf_17460967a448
tags: ["environment variables", "YAML configuration", "API key masking", "provider configuration", "grep", "commandrun"]
timestamp: 2026-12-14T04:51:53.475769+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 4
confidence: 1
---
# Summary

A terminal command inspected Hermes configuration for 'kilo' references, revealing API keys and provider mappings in ~/.hermes/.env and ~/.hermes/config.yaml. The YAML routes multiple components to the kilocode provider using kilo-auto and subquadratic models, with various timeouts. Secrets were truncated via sed to show only the first six characters.

## Facts
- Command: grep -n -i 'kilo' ~/.hermes/.env | sed -E 's/(=.{6})[A-Za-z0-9._-]+/\1…/'; echo '--- config.yaml kilo ---'; grep -n -i -A3 'kilo' ~/.hermes/config.yaml | sed -E 's/(key.*: *.{6})[A-Za-z0-9._-]+/\1…/' | head -40
- .env line 472: KILO_API_KEY=***; line 473: KILocode_API_KEY=***; line 470 is commented # KILO_API_KEY=***
- config.yaml maps kilocode provider to models kilo-auto/small, kilo-auto/free, kilo-auto/efficient, and subquadratic/subq-savant-1.4
- Configured components include compression, curator, kanban_decomposer, mcp, monitor, review, session_search, skills_hub, title_generation
- Observed timeouts: 30, 120, 600, 60, 45 seconds across components; some api_key fields are empty strings
- Exit code 0, no error; duration 88 ms

## Concepts
- environment variables
- YAML configuration
- API key masking
- provider configuration
- grep

## Files
- `~/.hermes/.env`
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
