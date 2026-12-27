---
type: Search
title: Search KILO references across ~/.hermes markdown skills
description: Grep for kilo/base/model/compress patterns in markdown files
resource: agentmemory://observation/obs_mwupxr8e_419d87a18195
tags: ["Kilo gateway", "KILOCODE_API_KEY", "kilo-auto routing", "base_url configuration", "search"]
timestamp: 2026-11-24T13:16:35.486452+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 3
confidence: 1
---
# Summary

Searched all markdown skill files under ~/.hermes for Kilo-related references and found 50 matches spanning configuration, benchmarking, model switching, provider catalogs, usage APIs, UI plugins, and integrations. Output was truncated, so additional matches beyond the listed files may exist.

## Facts
- Tool: search_files with glob "*.md" under /Users/davec/.hermes, pattern "KILO|kilo.*base|base.*kilo|kilo.*model|kilo.*compress"
- Total matches: 50, output truncated
- free-model-benchmark/SKILL.md: kilo free models work anonymously (no token; 200 req/hr per IP), Safari-UA fix
- configuration/hermes-config-layering/SKILL.md: base_url https://api.kilo.ai/api/gateway
- macos/bettertouchtool/SKILL.md: https://api.kilo.ai/api/gateway base rejected
- mlops/turboquant-model-switch/SKILL.md: resets model to kilocode/tencent/hy3:free with empty base_url
- research/provider-catalogs/SKILL.md: lists kilo-auto/efficient, small, free routes; KILOCODE_API_KEY auth; live config locations
- research/provider-catalogs/references/kilo-gateway-models.md: model catalog with context/output limits and pricing
- research/provider-catalogs/references/kilo-usage-api.md: tRPC usage procedures, KILOCODE_API_KEY
- software-development/hermes-ui/references/desktop-plugins.md: host.state.model atom, kilo-auto/efficient example
- integrations/kilo-code-integration/SKILL.md: verify_kilo_hooks.sh probe requirement

## Concepts
- Kilo gateway
- KILOCODE_API_KEY
- kilo-auto routing
- base_url configuration

## Files
- `/Users/davec/.hermes/skills/mlops/free-model-benchmark/SKILL.md`
- `/Users/davec/.hermes/skills/configuration/hermes-config-layering/SKILL.md`
- `/Users/davec/.hermes/skills/macos/bettertouchtool/SKILL.md`
- `/Users/davec/.hermes/skills/mlops/turboquant-model-switch/SKILL.md`
- `/Users/davec/.hermes/skills/research/provider-catalogs/SKILL.md`
- `/Users/davec/.hermes/skills/research/provider-catalogs/references/kilo-usage-api.md`
- `/Users/davec/.hermes/skills/research/provider-catalogs/references/kilo-gateway-models.md`
- `/Users/davec/.hermes/skills/software-development/hermes-ui/references/desktop-plugins.md`
- `/Users/davec/.hermes/skills/integrations/kilo-code-integration/SKILL.md`

_Importance: 3 · Confidence: 1_
