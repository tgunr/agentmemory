---
type: discovery
title: Schema exploration of opencode_schema.json
description: Searching for key configuration fields in JSON schema
resource: agentmemory://observation/obs_mrtm4tcu_ca3ae8a2d84a
tags: ["JSON Schema", "mDNS service discovery", "CORS configuration", "Git reference config", "discovery"]
timestamp: 2026-07-20T19:23:48.507891+00:00
source: agentmemory
session_id: 20260720_141942_a3ced1
importance: 5
confidence: 1
---
# Summary

The search identified the structure of the system's JSON schema. It reveals configuration parameters for server settings (mDNS, CORS) and Git-based reference configurations.

## Facts
- File path: /tmp/opencode_schema.json
- Defines LogLevel as a string enum (DEBUG, etc.)
- ServerConfig includes port (integer), hostname (string), mdns (boolean), and mdnsDomain (string, default: opencode.local)
- ServerConfig supports CORS via an array of strings
- ConfigV2.Reference.Git schema includes repository, branch, description, and hidden status

## Concepts
- JSON Schema
- mDNS service discovery
- CORS configuration
- Git reference config

## Files
- `/tmp/opencode_schema.json`

_Importance: 5 · Confidence: 1_
