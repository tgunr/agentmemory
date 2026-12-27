---
type: CommandRun
title: AgentMemory Hermes skill: 940-line heading map
description: Inspected the AgentMemory Hermes integration skill with grep
resource: agentmemory://observation/obs_mu73guxh_746f09e57f1b
tags: ["AgentMemory Hermes integration", "MCP server configuration", "Debian/Linux deployment", "observer plugin 401", "missing .env secret fallback", "runtime health diagnostics", "OKF mirrors", "local Ollama compression", "commandrun"]
timestamp: 2026-09-18T15:09:28.842293+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 2
confidence: 1
---
# Summary

A grep command inventoried the AgentMemory Hermes integration skill, confirming it is a 940-line reference with detailed deployment, configuration, troubleshooting, and runtime diagnostics. The heading map highlights known failure modes such as observer plugin 401 and viewer first-run ambiguity, making the skill useful for diagnosing integration and UI issues.

## Facts
- File: ~/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md contains 940 lines and grep exited 0.
- Top-level sections cover secret resolution (line 13), session registration (21), title sync (30), profile configuration requirements (65), stale session data override (118), MCP server config format (146), Debian/Linux AgentMemory setup (164), Multi-Profile Kilo Code Audit (302), observer plugin 401 / missing .env secret fallback (316), benign placeholder observations (389), common issues (399), do-not-strip working integration guidance (422), and runtime health diagnostics (431).
- Debian/Linux subsection details include prerequisites (168), clone/build (175), iii-config.yaml LAN binding (186), Debian wrapper script (205), Hermes MCP server entry (269), and verification (281); expected JSON service/status probe is {"service":"agentmemory","status":"ok",...}.
- Runtime diagnostics include curl auth probes (442), verified endpoint map dated 2026-07-20 (454), log signatures (471), known degradation patterns and first fixes (481), OKF mirrors for AgentMemory + Hermes conversations (550), local Ollama compression responsiveness (602), and viewer first-run/all-zeros with two distinct mechanisms (631 onward).
- Notable warning: Observer Plugin 401 is documented as the PRIMARY CAUSE of “UI shows nothing” due to missing `.env` secret fallback; “Placeholder” observations in populated sessions are described as benign and usually not the observer.
- The skill also warns not to strip a working integration and includes a multi-profile Kilo Code audit section.

## Concepts
- AgentMemory Hermes integration
- MCP server configuration
- Debian/Linux deployment
- observer plugin 401
- missing .env secret fallback
- runtime health diagnostics
- OKF mirrors
- local Ollama compression
- viewer first-run/all-zeros diagnosis

## Files
- `~/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`

_Importance: 2 · Confidence: 1_
