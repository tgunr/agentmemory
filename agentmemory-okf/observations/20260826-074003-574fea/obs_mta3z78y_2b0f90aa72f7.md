---
type: CommandRun
title: Searched Hermes profiles for quick_commands and provider ports
description: grep across ~/.hermes/profiles/*/config.yaml
resource: agentmemory://observation/obs_mta3z78y_2b0f90aa72f7
tags: ["Hermes profiles", "YAML config", "quick_commands", "base_url", "provider port 8000 vs 8001", "commandrun"]
timestamp: 2026-08-26T13:07:20.807621+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 4
confidence: 1
---
# Summary

Ran a terminal grep to inventory quick_commands template keys (tq08, tq14, tq27) and provider base_url/api ports across all Hermes profiles. Found quick_commands present in 9 of 10 profiles, and provider endpoints split between ports 8000 and 8001, with develop and ollama using both. This matters for understanding which profiles target which local backend services.

## Facts
- quick_commands with tq08, tq14, tq27 keys exist in profiles: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- Providers reference both localhost:8000/v1 and localhost:8001/v1 (and 127.0.0.1 variants) across profiles
- ai, cc, personal, ranch profiles point API/base_url to port 8001
- develop and ollama profiles mix port 8000 and 8001 references
- default profile had no base_url/api lines matching 8000/8001 in output

## Concepts
- Hermes profiles
- YAML config
- quick_commands
- base_url
- provider port 8000 vs 8001

## Files
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/personal/config.yaml`
- `/Users/davec/.hermes/profiles/ranch/config.yaml`
- `/Users/davec/.hermes/profiles/shop/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`

_Importance: 4 · Confidence: 1_
