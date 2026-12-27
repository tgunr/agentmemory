---
type: CommandRun
title: Explored MCP_Local agentmemory project directory structure
description: Terminal listing of /Users/davec/MCP_Local/ to inspect project layout and build artifacts
resource: agentmemory://observation/obs_my47hvkm_196e3f72ddac
tags: ["agentmemory monorepo", "pnpm workspace", "dist build artifacts", "macOS launchd integration", "Claude Code plugin", "Codex plugin", "commandrun"]
timestamp: 2026-12-26T09:17:45.622853+00:00
source: agentmemory
session_id: local-81be7335add5d9471b011f22928bcd5c7f93dbfe63ec69812bc98343b5471ace
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to list the contents of /Users/davec/MCP_Local/ and probe for an agentmemory subdirectory, its dist folder, and an external volume at /Volumes/AI/agentmemory. The output revealed a full agentmemory monorepo at the MCP_Local root with source, packages, built dist artifacts, documentation, and macOS launchd integration. The external volume path appears inaccessible.

## Facts
- Command completed successfully with status ok, duration 963ms, no error
- Task ID: cron:df2ba22a5941:207e61a4b49b49dca438600b0ffe7eb7
- Tool call ID: call-c5587db9-2845-4e97-ab99-eaf8b95615c3
- /Users/davec/MCP_Local/ contains the agentmemory project root with package.json, pnpm-lock.yaml, AGENTS.md, README.md, DESIGN.md, CHANGELOG.md
- Project directories include src, packages, plugin, dist, docs, test, scripts, deploy, data, benchmark, eval, examples, integrations, assets
- Build/dist directory exists at /Users/davec/MCP_Local/dist/ (dated Aug 23 04:19)
- Agent-related plugin dirs present: .claude-plugin and .codex-plugin
- Configuration files: iii-config.yaml, iii-config.docker.yaml, docker-compose.yml, agentmemory.code-workspace
- Patch files present: discovered-repos-profile-scoping.patch and fix-discovered-repos-profile-scoping.patch (dated Jul 4)
- Launchd integration script: launchd-wrapper.sh (dated Jul 2)
- Large log file: agentmemory.log (3.5MB, dated May 27 2026)
- /Volumes/AI/agentmemory was not accessible per the command's fallback echo (though output was truncated before showing that final section)

## Concepts
- agentmemory monorepo
- pnpm workspace
- dist build artifacts
- macOS launchd integration
- Claude Code plugin
- Codex plugin

## Files
- `/Users/davec/MCP_Local/package.json`
- `/Users/davec/MCP_Local/pnpm-lock.yaml`
- `/Users/davec/MCP_Local/AGENTS.md`
- `/Users/davec/MCP_Local/DESIGN.md`
- `/Users/davec/MCP_Local/dist`
- `/Users/davec/MCP_Local/src`
- `/Users/davec/MCP_Local/packages`
- `/Users/davec/MCP_Local/plugin`
- `/Users/davec/MCP_Local/launchd-wrapper.sh`
- `/Users/davec/MCP_Local/iii-config.yaml`

_Importance: 4 · Confidence: 1_
