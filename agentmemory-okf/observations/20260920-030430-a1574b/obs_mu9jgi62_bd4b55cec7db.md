---
type: Search
title: Grep finds token and telegram config entries
description: Searched ~/.hermes/profiles/cc/config.yaml for token/telegram references
resource: agentmemory://observation/obs_mu9jgi62_bd4b55cec7db
tags: ["YAML configuration", "environment variables", "secret management", "telegram integration", "配置文件", "令牌管理", "search"]
timestamp: 2026-09-20T08:12:38.518859+00:00
source: agentmemory
session_id: 20260920_030430_a1574b
importance: 5
confidence: 1
---
# Summary

A grep command searched the Hermes profile config YAML for case-insensitive matches of "token" or "telegram". It found telegram sections at lines 373, 552, 866, and 1061, token analytics disabled at line 388, a masked access token environment reference at line 852, and Jira/Confluence API token environment variable references at lines 949-952, revealing the integration and secret configuration structure.

## Facts
- File searched: ~/.hermes/profiles/cc/config.yaml
- Line 373: telegram section found
- Line 388: show_token_analytics: false
- Line 552: telegram section found
- Line 852: access_token_env: *** (value masked)
- Line 866: telegram section found
- Line 949: CONFLUENCE_API_TOKEN: ${CONFLUENCE_API_TOKEN}
- Line 952: JIRA_API_TOKEN: ${JIRA_API_TOKEN}
- Line 1061: telegram section found
- Exit code: 0, no errors

## Concepts
- YAML configuration
- environment variables
- secret management
- telegram integration
- 配置文件
- 令牌管理

## Files
- `~/.hermes/profiles/cc/config.yaml`

_Importance: 5 · Confidence: 1_
