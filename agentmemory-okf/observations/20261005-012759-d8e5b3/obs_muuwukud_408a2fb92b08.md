---
type: CommandRun
title: Hermes config upgraded to efficient models
description: Ran Python script to edit /Users/davec/.hermes/config.yaml and verified via YAML load
resource: agentmemory://observation/obs_muuwukud_408a2fb92b08
tags: ["LLM model routing configuration", "MoA aggregator model switching", "Hermes config.yaml", "commandrun"]
timestamp: 2026-10-05T07:10:39.875067+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

A Python script performed targeted string/regex replacements on the Hermes config YAML to switch several models from free/claude to efficient variants, then validated the changes by parsing the YAML and printing key fields. All edits applied successfully and were confirmed by the verification output.

## Facts
- model.default changed from kilo-auto/free to kilo-auto/efficient
- moa top-level aggregator model changed from kilo-auto/free to kilo-auto/efficient (provider kilocode)
- moa preset free-mix aggregator model changed from kilo-auto/free to kilo-auto/efficient (provider kilocode)
- auxiliary.approval model changed from anthropic/claude-sonnet-5 to kilo-auto/free (provider kilocode, timeout 30)
- Verification printed model.default=kilo-auto/efficient, moa aggregators=kilo-auto/efficient, auxiliary.approval.model=kilo-auto/free

## Concepts
- LLM model routing configuration
- MoA aggregator model switching
- Hermes config.yaml

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
