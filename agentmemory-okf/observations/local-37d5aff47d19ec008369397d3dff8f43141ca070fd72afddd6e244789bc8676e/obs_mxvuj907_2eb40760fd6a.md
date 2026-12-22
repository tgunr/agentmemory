---
type: CommandRun
title: Searched X-Hermes header references and listed project structure
description: Ran recursive grep for X-Hermes-Session-Key/X-Hermes plus ls in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxvuj907_2eb40760fd6a
tags: ["X-Hermes-Session-Key header", "hermes_cli middleware", "project structure exploration", "commandrun"]
timestamp: 2026-12-20T12:52:45.267658+00:00
source: agentmemory
session_id: local-37d5aff47d19ec008369397d3dff8f43141ca070fd72afddd6e244789bc8676e
importance: 5
confidence: 1
---
# Summary

A terminal command searched the Hermes agent project for references to X-Hermes-Session-Key and X-Hermes headers, revealing their use across eval probes, CLI middleware, web routers, gateway connection modules, and built web assets. The directory listing showed the project is a monorepo-style Python/Node project with apps split into bootstrap-installer, desktop, docs, and shared. This establishes where session-key authentication headers are consumed and how the project is organized.

## Facts
- Command: grep -rln "X-Hermes-Session-Key|X-Hermes" --exclude-dir=node_modules --exclude-dir=.build . | head -20; ls; ls apps
- 20 files matched the X-Hermes header search, including evals/desktop_bug_campaign/*.{mjs,py}, evals/api_delegation_http_probe.py, and multiple hermes_cli modules
- Key Python files with references: hermes_cli/plugins_activation.py, hermes_cli/gateway_connections_probe.py, hermes_cli/dashboard_auth/middleware.py, hermes_cli/web_routers/webapp.py, hermes_cli/web_routers/peer.py, hermes_cli/gateway_connections_ssh.py
- JS assets with references: hermes_cli/web_dist/assets/SessionsPage-BoefaURH.js and hermes_cli/web_dist/assets/api-CIqPFw44.js
- apps directory contains: bootstrap-installer, desktop, docs, shared
- Root directory contains hermes_cli, hermes_agent, hermes_platform, gateway, persistence, plugins, skills, web, website, and many config/scripts

## Concepts
- X-Hermes-Session-Key header
- hermes_cli middleware
- project structure exploration

## Files
- `./evals/desktop_bug_campaign/native_ready_probe.mjs`
- `./evals/desktop_bug_campaign/history_live.py`
- `./evals/desktop_bug_campaign/leases_live.py`
- `./evals/api_delegation_http_probe.py`
- `./hermes_cli/plugins_activation.py`
- `./hermes_cli/gateway_connections_probe.py`
- `./hermes_cli/dashboard_auth/middleware.py`
- `./hermes_cli/web_routers/webapp.py`
- `./hermes_cli/web_routers/webapp_relay_proxy.py`
- `./hermes_cli/web_routers/peer.py`
- `./hermes_cli/gateway_connections_ssh.py`
- `./hermes_cli/web_dist/assets/SessionsPage-BoefaURH.js`
- `./hermes_cli/web_dist/assets/api-CIqPFw44.js`
- `apps`

_Importance: 5 · Confidence: 1_
