---
type: CommandRun
title: Created and validated Abacus export converter script
description: Python heredoc wrote 5877-byte script, syntax check passed
resource: agentmemory://observation/obs_mti8kxqc_480b975964bf
tags: ["OKF v0.1", "Abacus.ai export conversion", "conversation normalization", "commandrun"]
timestamp: 2026-09-01T05:38:22.786215+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

A Python converter script was written via heredoc and syntax-validated. It parses Abacus.ai deployment conversation JSON exports and emits one OKF v0.1 record per conversation, extracting user text and bot segments (including code fences, image generation prompts, attachments, deep-agent redirects, and artifact titles) into normalized content. Project and deployment names are mapped by deployment ID prefix.

## Facts
- Command wrote 5877 bytes to disk and reported "syntax OK"
- Script converts Abacus.ai deployment conversation exports (getDeploymentConversation JSON) to OKF v0.1 records
- Reads from /tmp/abacus-export/full/*.json, writes to ~/data/consolidated-okf/incoming/abacus/
- Handles USER text and BOT segments: text, markdown, code, image_url, attachments, redirect_to_deep_agent, playground artifacts
- Project mapping: 8c5cbe314/93e37339e/9b6a28428 -> AI Vault; 14dbc716dc -> chatllm-teams
- Deployment name mapping: 8c5cbe314 -> AbacusAI; 93e37339e/9b6a28428 -> Team Chat (chatllm-teams)

## Concepts
- OKF v0.1
- Abacus.ai export conversion
- conversation normalization

## Files
- `/tmp/abacus-export/full/*.json`
- `~/data/consolidated-okf/incoming/abacus/`

_Importance: 5 · Confidence: 1_
