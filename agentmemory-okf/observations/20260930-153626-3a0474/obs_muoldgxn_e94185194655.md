---
type: discovery
title: Listed available agent skills via skills_list tool
description: post_tool_call hook returned skill catalog (output truncated)
resource: agentmemory://observation/obs_muoldgxn_e94185194655
tags: ["agent skills catalog", "Cloudflare Agents SDK", "computer-use automation", "discovery"]
timestamp: 2026-09-30T21:02:48.824954+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 2
confidence: 1
---
# Summary

The skills_list tool was invoked via a post_tool_call hook and returned a catalog of available agent capabilities. The list includes Cloudflare-focused skills (agents-sdk, cloudflare, durable-objects, cloudflare-email-service), desktop automation (computer-use), and miscellaneous utilities (diy, gcode-resume, hermes skills). The output was truncated, so the full inventory is not captured.

## Facts
- Tool skills_list was called with empty input and returned success: true
- Visible skills include agents-sdk, cloudflare, cloudflare-email-service, cloudflare-one, computer-use, durable-objects, diy, gcode-resume, and hermes-related skills
- agents-sdk skill covers Cloudflare Workers Agents SDK: state management, callable RPC, Workflows, durable execution, queues, retries, observability, and React hooks
- computer-use skill enables background desktop control (clicking, typing, scrolling, dragging) on macOS, Windows, Linux
- Output was truncated after hermes-slash-command-dispatch; total skill count unknown

## Concepts
- agent skills catalog
- Cloudflare Agents SDK
- computer-use automation

_Importance: 2 · Confidence: 1_
