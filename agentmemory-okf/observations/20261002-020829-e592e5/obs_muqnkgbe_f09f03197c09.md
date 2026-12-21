---
type: CommandRun
title: Kilo/Kilocode provider and key lookup in Hermes profiles
description: Searched ~/.hermes config files for kilo, kilo-auto, and KILOCODE_API_KEY entries
resource: agentmemory://observation/obs_muqnkgbe_f09f03197c09
tags: ["Hermes profile configuration", "kilo-auto model routing", "KILOCODE_API_KEY", "commandrun"]
timestamp: 2026-10-02T07:39:46.198932+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

Ran grep commands across Hermes profile configs to check for kilo provider definitions, kilo-auto model references, and KILOCODE_API_KEY presence. Results show kilo-auto is used as a default model in cc and worker profiles, with full model definitions only in worker config, and the API key present in worker and root config but missing from cc profile.

## Facts
- profiles/cc/config.yaml has no top-level "kilo:" provider entry
- profiles/cc/config.yaml line 3 sets default model to kilo-auto/free
- profiles/worker/config.yaml references kilo-auto/efficient (lines 3, 10) and defines kilo-auto/balanced, kilo-auto/efficient, kilo-auto/free (lines 13, 15, 17)
- KILOCODE_API_KEY appears once in profiles/worker/config.yaml and once in root config.yaml; absent from cc, default, ollama profiles

## Concepts
- Hermes profile configuration
- kilo-auto model routing
- KILOCODE_API_KEY

## Files
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/worker/config.yaml`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
