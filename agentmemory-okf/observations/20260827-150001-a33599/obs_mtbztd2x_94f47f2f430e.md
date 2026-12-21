---
type: CommandRun
title: Listed available skills via skills_list tool
description: post_tool_call hook returned skill catalog
resource: agentmemory://observation/obs_mtbztd2x_94f47f2f430e
tags: ["skills_list", "skill catalog", "Cloudflare development skills", "agent capabilities", "commandrun"]
timestamp: 2026-08-27T20:46:22.319468+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 2
confidence: 1
---
# Summary

The skills_list tool was invoked to enumerate available skills for the AI coding agent. It returned a catalog spanning Cloudflare development, AI agents, email service, Zero Trust, Durable Objects, desktop automation, DIY assistance, QA, naming utilities, and terminal operations. Most skills are retrieval-first, preferring current documentation over embedded knowledge.

## Facts
- Tool: skills_list invoked with empty input {} returned success: true
- Visible skills: agents-sdk, cloudflare, cloudflare-email-service, cloudflare-one, cloudflare-one-migrations, computer-use, diy, dogfood, durable-objects, hermes-slash-command-dispatch, name-assistant, project-name-master, terminal-tool-selection, parked-mode
- Skills cover Cloudflare platform development (Workers, Durable Objects, Agents SDK, Email Service, Cloudflare One), desktop automation, DIY, QA, naming utilities, and terminal operations
- Most skills have category: null; parked-mode category truncated starting with "ag"
- Output was truncated after 14 skills; full list not captured
- Most skills bias towards retrieval from Cloudflare docs over pre-trained knowledge

## Concepts
- skills_list
- skill catalog
- Cloudflare development skills
- agent capabilities

_Importance: 2 · Confidence: 1_
