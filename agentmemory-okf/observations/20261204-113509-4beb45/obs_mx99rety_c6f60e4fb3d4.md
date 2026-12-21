---
type: CommandRun
title: Check AI model environment variables via python3 -c
description: Terminal command listing environment variables for AI model configuration
resource: agentmemory://observation/obs_mx99rety_c6f60e4fb3d4
tags: ["environment variables", "AI model configuration", "KILO API key", "script execution flag", "commandrun"]
timestamp: 2026-12-04T17:40:18.262591+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to discover environment variables related to AI model providers. It found four relevant variables including KILO_API_KEY and VISION_TOOLS_DEBUG. The command was auto-approved after being flagged for script execution via the -c flag.

## Facts
- Command: python3 -c 'import os; print("available model vars",sorted(k for k in os.environ if any(a in k for a in ("KILO","OPENROUTER","VISION","ANTHROPIC","OPENAI","GEMINI","GOOGLE"))))'
- Found env vars: AUXILIARY_VISION_MODEL, AUXILIARY_VISION_PROVIDER, KILO_API_KEY, VISION_TOOLS_DEBUG
- Exit code: 0, no error
- Command was flagged for script execution via -c flag and auto-approved by an 'always' approval
- Task ID: sa-0-16794fa9

## Concepts
- environment variables
- AI model configuration
- KILO API key
- script execution flag

_Importance: 3 · Confidence: 1_
