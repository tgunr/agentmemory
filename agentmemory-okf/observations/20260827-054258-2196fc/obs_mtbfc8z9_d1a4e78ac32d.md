---
type: CommandRun
title: Secret scanning script executed across configuration profiles
description: Ran /tmp/xf_secrets.py with Python 3.13.2 from /Users/davec
resource: agentmemory://observation/obs_mtbfc8z9_d1a4e78ac32d
tags: ["secrets scanning", "environment variables", "MCP servers", "configuration diff", "commandrun"]
timestamp: 2026-08-27T11:13:11.176701+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 5
confidence: 1
---
# Summary

Executed a secrets/configuration diff script (/tmp/xf_secrets.py) using Python 3.13.2 from /Users/davec. The script reports per-profile changes across GLOBAL, ai, cc, default, develop, ollama, personal, ranch, and shop sections, listing shared environment variable secrets and newly added MCP servers such as cloudflare, hugging_face, paypal, stripe, Homebrew, and canva. The ranch profile also deduplicated external_dirs, and the output was truncated after the shop section.

## Facts
- Command: cd /Users/davec && /Users/davec/.pyenv/versions/3.13.2/bin/python3.13 /tmp/xf_secrets.py
- Script output: "=== CHANGES PER FILE ===" with per-profile sections
- Profiles scanned: GLOBAL, ai, cc, default, develop, ollama, personal, ranch, shop (output truncated)
- Detected env var references: AGENTMEMORY_SECRET, BRAVE_API_KEY, CONFLUENCE_API_TOKEN, JIRA_API_TOKEN, REDMINE_API_KEY, DOCMOST_PASSWORD, GEMINI_API_KEY, OPENAI_API_KEY, XAI_API_KEY, OPENROUTER_API_KEY, web.password, headers.Authorization
- Added servers detected: comfyui, cloudflare, hugging_face, paypal, stripe, Homebrew, canva, desktop-commander, git, basic-memory, context7, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, puppeteer, atlassian, redmine, docmost, zen, ollama-router
- ranch profile also reported DEDUPED external_dirs

## Concepts
- secrets scanning
- environment variables
- MCP servers
- configuration diff

## Files
- `/tmp/xf_secrets.py`

_Importance: 5 · Confidence: 1_
