---
type: discovery
title: Available agent skills enumerated via skills_list
description: skills_list returned success with multiple skill definitions
resource: agentmemory://observation/obs_mt1hiioy_b4a87d42e2b0
tags: ["skills_list", "agent skills", "Cloudflare development skills", "skill discovery", "discovery"]
timestamp: 2026-08-20T12:16:21.533825+00:00
source: agentmemory
session_id: 20260820_065954_7c4c55
importance: 2
confidence: 1
---
# Summary

The skills_list tool was called with empty input to enumerate available agent skills. It returned a successful response containing skill definitions spanning Cloudflare development (agents-sdk, cloudflare, durable-objects, email service, Cloudflare One), general utilities (computer-use, diy, dogfood), and naming assistance. All skills currently have null categories, and Cloudflare skills are configured to prefer doc retrieval over pre-trained knowledge.

## Facts
- skills_list returned success: true with a list of available skills
- Visible skills include agents-sdk, cloudflare, cloudflare-email-service, cloudflare-one, cloudflare-one-migrations, computer-use, diy, dogfood, durable-objects, name-assistant, project-name-master, sandbox-migrate-to-next, and sandbox-next
- All listed skills have category: null
- Cloudflare-related skills bias towards retrieval from Cloudflare docs over pre-trained knowledge
- Output was truncated after the sandbox-next skill description

## Concepts
- skills_list
- agent skills
- Cloudflare development skills
- skill discovery

_Importance: 2 · Confidence: 1_
