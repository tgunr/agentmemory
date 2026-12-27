---
type: CommandRun
title: Abacus.ai to OKF v0.1 conversion script and bundle sample
description: Terminal command read a Python migration script and an OKF conversation bundle file
resource: agentmemory://observation/obs_mtj5keyw_8be90cd14c24
tags: ["OKF v0.1", "Abacus.ai export migration", "conversation data transformation", "YAML frontmatter", "commandrun"]
timestamp: 2026-09-01T21:01:45.794580+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the Abacus-to-OKF migration script and a sample converted conversation bundle. The script extracts conversation data from Abacus.ai JSON exports and normalizes it into OKF v0.1 records, handling multi-type message segments including images and code. The bundle sample confirms the output format: YAML frontmatter with metadata followed by markdown conversation content.

## Facts
- Script: ~/.hermes/scripts/abacus_to_okf.py converts Abacus.ai deployment conversation exports to OKF v0.1
- Reads JSON from /tmp/abacus-export/full/*.json, writes OKF records to ~/data/consolidated-okf/incoming/abacus/
- Project ID mapping: 8c5cbe314, 93e37339e, 9b6a28428 map to "AI Vault"; 14dbc716dc maps to "chatllm-teams"
- Deployment name mapping: 8c5cbe314 = AbacusAI; 93e37339e and 9b6a28428 = Team Chat (chatllm-teams)
- Script handles USER text and BOT segments: text, markdown, code fences, image_url with generation prompt, attachments, deep agent redirects, playground artifacts
- Bundle sample: ~/data/consolidated-okf/bundle/abacus__100885d42d.md is OKF v0.1 YAML-frontmatter conversation with session_id 100885d42d, title "Engraving Acrylic with Diode Lasers", 22 messages, project AI Vault, deployment AbacusAI

## Concepts
- OKF v0.1
- Abacus.ai export migration
- conversation data transformation
- YAML frontmatter

## Files
- `~/.hermes/scripts/abacus_to_okf.py`
- `~/data/consolidated-okf/bundle/abacus__100885d42d.md`

_Importance: 5 · Confidence: 1_
