---
type: discovery
title: Explore Hermes configuration for Google/Gmail connectors
description: Investigating ~/.hermes directory for Workspace integration settings
resource: agentmemory://observation/obs_mtcucpsl_769224e6613f
tags: ["Google Workspace integration", "plugin architecture", "profile management", "google_chat", "google_meet", "discovery"]
timestamp: 2026-08-28T11:01:13.746542+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_060046
importance: 4
confidence: 1
---
# Summary

The agent performed a broad search within the ~/.hermes directory to identify potential configurations or plugins for Gmail and Google Workspace. The search confirmed the existence of documentation, plugins for Google Chat/Meet, and icon assets, but did not find an immediate standalone 'gmail config' file in the root.

## Facts
- Directory ~/.hermes contains various profiles: ai, cc, default, develop, ollama, personal, ranch, shop, systems.
- Search for "gmail" and "google" revealed documentation for Google Workspace skills and plugins for Google Chat and Google Meet.
- Found Google-related stubs in LSP pyright stubs: google-cloud-ndb and protobuf/google.
- Plugin paths identified: ~/.hermes/hermes-agent/plugins/platforms/google_chat and google_meet.

## Concepts
- Google Workspace integration
- plugin architecture
- profile management
- google_chat
- google_meet

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles`
- `~/.hermes/hermes-agent/plugins/platforms/google_chat`
- `~/.hermes/hermes-agent/plugins/platforms/google_meet`
- `~/.hermes/hermes-agent/website/docs/user-guide/skills/google-workspace.md`

_Importance: 4 · Confidence: 1_
