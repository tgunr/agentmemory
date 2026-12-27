---
type: FileRead
title: Read hermes-browser-extension plugin catalog YAML
description: /Users/davec/.hermes/hermes-agent/plugin-catalog/hermes-browser-extension.yaml
resource: agentmemory://observation/obs_mxvum90d_c1fcabaa1d04
tags: ["plugin catalog YAML", "Hermes browser extension integration", "companion-plugin", "fileread"]
timestamp: 2026-12-20T12:55:05.243378+00:00
source: agentmemory
session_id: local-37d5aff47d19ec008369397d3dff8f43141ca070fd72afddd6e244789bc8676e
importance: 2
confidence: 1
---
# Summary

Read the plugin catalog entry YAML for the Hermes Browser Extension companion plugin. The file defines metadata, capabilities, and known issues for integrating Hermes with a separately installed browser extension that provides page context and browser control tools.

## Facts
- Plugin name: hermes-browser-extension, version 0.4.1, maintainer: abundantbeing, tier: community, category: web
- Repo: https://github.com/abundantbeing/hermes-browser-extension, SHA: 438460d460e67855d1183f6fc7a149292f3f722f, subdir: companion-plugin
- Requires Hermes >=0.22; provides 28 browser/tab tools and 3 hooks (pre_llm_call, pre_tool_call, post_tool_call); no middleware or required env vars
- Known issues: separate browser extension install required, remove older hermes-browser-companion plugin to avoid duplicate registrations, multiplexed gateway route limitations for named profiles

## Concepts
- plugin catalog YAML
- Hermes browser extension integration
- companion-plugin

## Files
- `/Users/davec/.hermes/hermes-agent/plugin-catalog/hermes-browser-extension.yaml`

_Importance: 2 · Confidence: 1_
