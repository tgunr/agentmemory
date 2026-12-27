---
type: CommandRun
title: Hermes MCP and tool inventory test
description: Checked Homebrew MCP connectivity and listed Hermes toolsets and MCP servers.
resource: agentmemory://observation/obs_muqhv63n_6c8fd6b2d0ed
tags: ["Hermes agent", "MCP servers", "toolset configuration", "stdio transport", "security approval", "Homebrew", "commandrun"]
timestamp: 2026-10-02T05:00:08.481130+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

A terminal diagnostic verified Homebrew MCP connectivity and enumerated Hermes toolsets and MCP servers. Homebrew connected over stdio to /opt/homebrew/bin/brew with no authentication. The run completed successfully after user approval of a flagged inline python3 invocation, showing many MCP servers enabled and several plugins disabled.

## Facts
- Executed a terminal diagnostic from /private/tmp that ran hermes mcp test Homebrew and hermes tools list; exit code was 0.
- Homebrew MCP test reported: Transport stdio to /opt/homebrew/bin/brew, Auth none, and Connected in 715ms.
- Enabled session tools included session_search, connections, clarify, delegation, cronjob, and computer_use.
- Disabled session tools included homeassistant, spotify, and yuanbao.
- CLI plugin toolsets: a2a was disabled; web-search-plus was enabled.
- MCP servers Homebrew, agentmemory, apple-mcp, atlassian, basic-memory, brave-search, browser-tools, canva, cloudflare, comfyui, context7, docmost, git, hugging_face, iMCP, macos-community, ollama-router, paypal, puppeteer, redmine, robinhood, sequential-thinking, stripe, and zen had all tools enabled.
- desktop-commander was excluded from read_file, read_multiple_files, write_file, create_directory, list_directory, move_file, get_file_info, edit_block, start_search, get_more_search_results, stop_search, and list_searches.
- The command included an inline python3 interpreter invocation; a HIGH security scan flagged it as suspicious and the user approved it.

## Concepts
- Hermes agent
- MCP servers
- toolset configuration
- stdio transport
- security approval
- Homebrew

_Importance: 3 · Confidence: 1_
