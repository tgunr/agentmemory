---
type: CommandRun
title: Inspected Hermes profiles and model/provider config
description: Read-only check of ~/.hermes/config.yaml and profile list to determine active LLM routing
resource: agentmemory://observation/obs_mupvaqrq_af7795760c9d
tags: ["Hermes config", "model provider routing", "kilocode", "local API base_url", "profiles", "commandrun"]
timestamp: 2026-10-01T18:28:23.938516+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 2
confidence: 1
---
# Summary

The agent ran a read-only diagnostic to map the Hermes environment's profiles and default model/provider routing. The config shows most sections routed through kilocode using kilo-auto/free, with a local apple-fm endpoint on localhost:8001/v1 and some auto/unset fallbacks. This matters for understanding which model handles requests when profiles are selected.

## Facts
- System time reported: Thu Oct 1 13:28:23 CDT 2026
- ~/.hermes/profiles/ contains: ai, cc, default, designer, develop, ollama, personal, ranch, shop, systems
- Root ~/.hermes/config.yaml primarily uses provider "kilocode" with model "kilo-auto/free" (lines ~37-38, 55-56, 61-62, 77-78, 83-84, 89-90, 101-102)
- A "apple-fm" provider entry points to base_url http://localhost:8001/v1 with model "system" (lines ~41-44)
- Several entries use provider "auto" with empty model/base_url (lines ~48-50, 66-68)
- profile_describer uses provider auto with empty model (lines ~70-74)
- One entry uses model "stepfun/step-3.7-flash:free" with provider kilocode (line ~106)
- Command exited with code 0 and no error

## Concepts
- Hermes config
- model provider routing
- kilocode
- local API base_url
- profiles

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/`

_Importance: 2 · Confidence: 1_
