---
type: CommandRun
title: Hermes config edited to replace TurboQuant with Ollama switch commands; YAML validation failed
description: Terminal python3 script modified /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mtbmufqd_34a0396080d8
tags: ["YAML configuration editing", "Ollama model switching", "Hermes config", "exec commands", "commandrun"]
timestamp: 2026-08-27T14:43:17.411865+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

A Python script replaced the retired TurboQuant configuration block in Hermes config.yaml with new exec commands that switch Ollama models via a helper script instead of tearing Ollama down. The text replacement succeeded, but the resulting YAML is malformed and fails safe_load validation with a ScannerError at line 673, column 65, requiring manual repair before Hermes can read the config.

## Facts
- Edited file: /Users/davec/.hermes/config.yaml
- Replaced 1012 chars with 596 chars in the exec block after "TurboQuant retired 2026-08-27" comment
- New block defines tq14 (qwen3:14b), tq8 (qwen3:latest-128k), tq27 (qwen3.6:27b-mlx), reset (hermes session reset), and tq-stop exec commands via ~/.hermes/scripts/ollama-switch.sh
- YAML re-validation failed: yaml.scanner.ScannerError "mapping values are not allowed here" at line 673, column 65
- Config file is currently malformed and cannot be parsed by yaml.safe_load

## Concepts
- YAML configuration editing
- Ollama model switching
- Hermes config
- exec commands

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
