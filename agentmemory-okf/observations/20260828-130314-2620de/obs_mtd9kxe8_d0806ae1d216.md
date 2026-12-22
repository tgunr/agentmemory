---
type: Search
title: Hermes pu/profile use command configuration found
description: Searched .hermes profiles directory for pu:, no-cd, profile use, projects use patterns
resource: agentmemory://observation/obs_mtd9kxe8_d0806ae1d216
tags: ["Hermes profile configuration", "pu command / projects use", "YAML exec hooks", "--no-cd flag", "search"]
timestamp: 2026-08-28T18:07:31.086212+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 5
confidence: 1
---
# Summary

A file search across the Hermes profile configuration directory discovered the `pu` command definition in config.yaml, which maps to a projects.py script using the --no-cd flag. Log files and interrupted turn records show active user discussion around `/pu Epoxy`, `hermes profile use cc`, and a suggestion that `/projects use projectName` might be preferable, indicating profile switching and project navigation are core workflows.

## Facts
- config.yaml lines 642-645 define a `pu:` exec hook running `python3 ~/.hermes/skills/productivity/projects/scripts/projects.py use --no-cd "$1"`
- config.yaml.bak-20260827-061040 contains container image config (nikolaik/python-nodejs:python3.11-nodejs20) but no pu hook
- interrupted_turns.json records a user prompt about `/pu Epoxy` showing suppressed cd and wrong folder after `hermes profile use cc`
- agent.log contains discussion that `/projects use projectName` would be a better idea
- Total match count: 212 across 21+ files in the profiles directory

## Concepts
- Hermes profile configuration
- pu command / projects use
- YAML exec hooks
- --no-cd flag

## Files
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml.bak-20260827-061040`
- `/Users/davec/.hermes/profiles/cc/desktop/interrupted_turns.json`
- `/Users/davec/.hermes/profiles/cc/logs/agent.log`

_Importance: 5 · Confidence: 1_
