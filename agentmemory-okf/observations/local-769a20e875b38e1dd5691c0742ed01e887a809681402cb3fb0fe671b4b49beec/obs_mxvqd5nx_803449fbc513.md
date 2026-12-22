---
type: Observation
title: manage_catalog tool capability described
description: tool_describe returned the full schema and behavior for the manage_catalog tool
resource: agentmemory://observation/obs_mxvqd5nx_803449fbc513
tags: ["Hermes catalog plugins", "hub skills", "catalog installation approval card", "Hermes カタログ プラグイン", "ハブ スキル", "observation"]
timestamp: 2026-12-20T10:56:02.534672+00:00
source: agentmemory
session_id: local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec
importance: 5
confidence: 1
---
# Summary

A tool_describe call was made for manage_catalog, returning its complete description and parameter schema. The tool enables searching and installing Hermes catalog plugins and hub skills within a chat profile, with install operations requiring user approval via cards and host-managed version/profile settings.

## Facts
- manage_catalog finds and installs Hermes catalog plugins and hub skills
- It supports two actions: 'search' (lists id, kind, display, tier, platforms, installed; changes nothing) and 'install' (shows one approval card per item, blocks until installed/skipped/failed or card closed)
- Install requires items array with kind and id per row, plus a one-line reason; the host decides source, version, profile, and settings
- Catalog plugins that are installed but not enabled are turned on automatically by the host
- Search parameters: action, kind (plugin|skill optional filter), query (words to match; empty lists plugins)

## Concepts
- Hermes catalog plugins
- hub skills
- catalog installation approval card
- Hermes カタログ プラグイン
- ハブ スキル

## Files
- `manage_catalog`

_Importance: 5 · Confidence: 1_
