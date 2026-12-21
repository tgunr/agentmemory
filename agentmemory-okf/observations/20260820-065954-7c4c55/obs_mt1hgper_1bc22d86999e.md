---
type: CommandRun
title: Inspect zap/OpenWarp crate layouts and recent zap commits
description: GitHub API comparison of AI-related crates and commit history
resource: agentmemory://observation/obs_mt1hgper_1bc22d86999e
tags: ["Rust workspace crates", "BYOP provider routing", "Anthropic API integration", "agent tool call extraction", "GitHub API repository contents", "Cargo.lock dependency pinning", "Cargo.lock 依赖版本锁定（dependency pinning）", "commandrun"]
timestamp: 2026-08-20T12:14:56.928393+00:00
source: agentmemory
session_id: 20260820_065954_7c4c55
importance: 6
confidence: 1
---
# Summary

The agent queried GitHub APIs to compare crate layouts in zerx-lab/zap and jjhiza/OpenWarp and list recent zap commits. zap exposes the AI crate plus SSH/sftp/sync crates, while OpenWarp adds firebase, GraphQL, LSP, and warp_server_client but omits zap_sftp, zap_sync, and warp_ssh_manager. Recent zap work includes BYOP provider routing and agent tool-execution fixes tied to Anthropic integration.

## Facts
- zerx-lab/zap includes an ai crate plus warp_ssh_manager, zap_sftp, and zap_sync crates.
- jjhiza/OpenWarp also includes an ai crate and adds firebase, graphql, lsp, warp_graphql_schema, and warp_server_client; its listed crates omit zap_sftp, zap_sync, and warp_ssh_manager.
- Both repositories share a large Rust crate workspace including warpui, warp_core, settings, and AI-related crates.
- Recent zap commits on 2026-07-09 include #306 BYOP Provider Routing fix for issue #302, enhancing Anthropic API integration and endpoint handling, and #305 BYOP Agent Tool Execution Fix for issue #300, implementing tool call extraction from assistant text.
- Other recent zap commits include #307 settings context-menu Cut/Copy/Paste targeting the right-clicked field, a build commit pinning Cargo.lock due to aws-* dependencies requiring rustc 1.94.1 such as aws-config 1.9.0 and aws-smithy-types 1.6.1, and #304 adding a Linux compensating Ctrl+V binding for EditorView paste.
- The terminal command was flagged [HIGH] by a security scan for piping curl output to python3, but exit_code was 0 and output was returned.

## Concepts
- Rust workspace crates
- BYOP provider routing
- Anthropic API integration
- agent tool call extraction
- GitHub API repository contents
- Cargo.lock dependency pinning
- Cargo.lock 依赖版本锁定（dependency pinning）

_Importance: 6 · Confidence: 1_
