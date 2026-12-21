---
type: CommandRun
title: Hermes skills search for scrape and web design
description: Terminal command executed via hermes CLI to query Skills Hub
resource: agentmemory://observation/obs_mxkvo08o_0b4afe9420a5
tags: ["skills discovery", "web scraping", "command-line interface", "skills hub", "commandrun"]
timestamp: 2026-12-12T20:38:58.872816+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to search the Hermes Skills Hub for "scrape" and "web design" skills. The scrape search returned 25 results including official skills like scrapling for stealth browsing, while web design returned 13 results. The operation completed successfully without errors, indicating the skills discovery mechanism is functional.

## Facts
- Command: hermes skills search "scrape" 2&>&1 | head -40; echo =====; hermes skills search "web design" 2&>&1 | head -40
- Search for "scrape" returned 25 results from Skills Hub
- Search for "web design" returned 13 results from Skills Hub
- Scrape results included skills from official, skills.sh, gstack, and clawhub sources
- Notable scrape skill: scrapling (official source) for stealth browsing and Cloudflare bypass
- Command completed successfully in 17397ms with no error

## Concepts
- skills discovery
- web scraping
- command-line interface
- skills hub

_Importance: 4 · Confidence: 1_
