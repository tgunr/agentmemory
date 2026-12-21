---
type: CommandRun
title: Hermes config search for MOA mixture found no hits
description: Searched three Hermes profile configs for moa/mixture references
resource: agentmemory://observation/obs_mtk477zt_ecbb0ced7c79
tags: ["configuration search", "MOA (Mixture of Agents)", "Hermes profiles", "commandrun"]
timestamp: 2026-09-02T13:11:16.787801+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 3
confidence: 1
---
# Summary

A Python script scanned three Hermes profile YAML configs under ~/.hermes for references to 'moa' or 'mixture' (case-insensitive), printing surrounding context lines for any matches. All three configs returned no hits, indicating MOA/mixture-of-agents configuration is not present in these profile files. This confirms there is no existing MOA configuration to build on or conflict with.

## Facts
- Searched /Users/davec/.hermes/profiles/default/config.yaml for 'moa' or 'mixture' - no hits
- Searched /Users/davec/.hermes/profiles/ollama/config.yaml for 'moa' or 'mixture' - no hits
- Searched /Users/davec/.hermes/profiles/ai/config.yaml for 'moa' or 'mixture' - no hits
- Python script used Path.home()/'.hermes' base, read lines with errors='ignore', printed context ±3 lines around matches
- Command exit code 0, no error output

## Concepts
- configuration search
- MOA (Mixture of Agents)
- Hermes profiles

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`

_Importance: 3 · Confidence: 1_
