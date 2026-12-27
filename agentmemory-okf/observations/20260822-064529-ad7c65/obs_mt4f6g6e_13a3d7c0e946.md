---
type: Observation
title: User profile memory writes rejected for exceeding character limit
description: Three memory.add operations failed because resulting memory would be 2,684/1,375 chars
resource: agentmemory://observation/obs_mt4f6g6e_13a3d7c0e946
tags: ["user profile memory", "memory character limit", "Ollama API", "SillyTavern roleplay", "Hermes config.yaml", "MCP router retirement", "skill naming conventions", "dispatch path debugging", "observation"]
timestamp: 2026-08-22T13:34:17.700127+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 6
confidence: 1
---
# Summary

The memory tool rejected a batch of three profile and feedback entries because they would push stored memory far past its 1,375-character cap. The content captures durable user preferences, environment details, and a debugging lesson about confirming live dispatch paths before patching. Retrying requires condensing or pruning existing memory entries in the same batch.

## Facts
- User is davec@mac.com; runs Mac and Linux at pve.local; prefers clean fresh installs from GitHub over migrating existing code or agent bundles.
- Delegates technical specifics ("i have no idea, you guess") but expects correct results; derives specs from live data (Ollama API, file sizes) instead of hardcoded estimates; knows local model sizes precisely (e.g., Laguna 33GB vs Ornith 9.7GB) and catches factual hardware errors.
- Prefers class-level/umbrella skill names over session- or domain-specific names (e.g., `projects` not `cnc-projects`, `systematic-debugging` not `debug-xyz-today`); narrow names only when the domain itself is narrow (openhue, touchdesigner-mcp); flag overlapping skills so the curator can consolidate.
- Active NSFW/literary AI roleplay via SillyTavern + Ollama with profile 'jo' persona; uses reference photos (e.g., /Volumes/alpha/private/AI/) for face consistency in image generation; prefers FAL image_generate over ComfyUI SD 1.5 for anatomy-sensitive prompts due to distortion issues.
- Slash commands like /route must work in the chat UI; if they fail with argparse help, the dispatch is the bug, not the script.
- MCP router retired; MCP servers are defined directly in Hermes config.yaml per profile.
- Has an abacus.ai account (davec@mac.com); session data pulled into project 'Abacus' at /Volumes/AI/Abacus; a password was entered in a prompt during a /optimize session on 2026-08-22 and is treated as secret, redacted in any saved content.
- 2026-08-22 feedback: "looks like your looping" — when debugging a live system, verify the actual dispatch path the running process uses before patching multiple files; confirm the running gateway has the patched code loaded (restart if needed) instead of patching in circles; do not patch all three dispatch paths until confirming which one live traffic actually hits.
- Memory write batch failed: after 3 adds memory would be 2,684/1,375 chars; current usage was 1,351/1,375 with 4 existing entries; the same batch must be retried with shortened entries or removal of existing ones.

## Concepts
- user profile memory
- memory character limit
- Ollama API
- SillyTavern roleplay
- Hermes config.yaml
- MCP router retirement
- skill naming conventions
- dispatch path debugging
- FAL image generation

## Files
- `/Volumes/AI/Abacus`
- `/Volumes/alpha/private/AI/`

_Importance: 6 · Confidence: 1_
