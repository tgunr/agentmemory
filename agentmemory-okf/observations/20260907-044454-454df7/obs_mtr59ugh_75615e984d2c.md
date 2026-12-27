---
type: Observation
title: Listed 7 available DevOps skills
description: skills_list category=devops returned a catalog of reusable operational skills.
resource: agentmemory://observation/obs_mtr59ugh_75615e984d2c
tags: ["DevOps skills", "skill discovery", "skill_view", "Docmost password reset", "Hermes cron troubleshooting", "Hermes plugin management", "MCP server relocation", "reverse proxy troubleshooting", "observation"]
timestamp: 2026-09-07T11:15:41.982932+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 2
confidence: 1
---
# Summary

The agent queried the available DevOps skill catalog and received seven relevant operational skills. This establishes which specialized procedures are available for password resets, cron/plugin issues, MCP relocation, proxy troubleshooting, and blocked shell commands.

## Facts
- Tool call succeeded with success=true and count=7 for category devops.
- Available skills: docmost-password-reset, hermes-cron-troubleshooting, hermes-plugin-management, mcp-server-relocation, reverse-proxy-debug, reverse-proxy-triage, and shell-command-patterns.
- docmost-password-reset resets a Docmost password in Postgres using container bcrypt.
- hermes-cron-troubleshooting fixes Hermes cron jobs that error or stop firing.
- hermes-plugin-management enables/disables Hermes plugins and fixes false doctor errors.
- mcp-server-relocation relocates TCC-blocked MCP servers to ~/MCP_Local.
- reverse-proxy-debug diagnoses subdomain/reverse-proxy outages with 503/502.
- reverse-proxy-triage diagnoses a proxied host 503 by tracing NAT to proxy to backend.
- shell-command-patterns addresses a hardline blocklist by writing a command to a file and running it with bash.
- The response hint says to use skill_view(name) to see full content, tags, and linked files.

## Concepts
- DevOps skills
- skill discovery
- skill_view
- Docmost password reset
- Hermes cron troubleshooting
- Hermes plugin management
- MCP server relocation
- reverse proxy troubleshooting
- shell command blocklist workaround

_Importance: 2 · Confidence: 1_
