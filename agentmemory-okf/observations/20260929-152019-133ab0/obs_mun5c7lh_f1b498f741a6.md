---
type: discovery
title: Inspect Hermes Bootstrap and CLI version
description: Investigating hermes_cli usage and bootstrap process
resource: agentmemory://observation/obs_mun5c7lh_f1b498f741a6
tags: ["bootstrap process", "Happy Eyeballs (RFC 8305)", "UTF-8 stdio hardening", "hermes_cli", "discovery"]
timestamp: 2026-09-29T20:46:10.032081+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

The user inspected the hermes_bootstrap.py file to understand how hermes_cli is integrated and how the environment is prepared. The investigation revealed details about UTF-8 handling on Windows and the implementation of Happy Eyeballs for network connections.

## Facts
- hermes_bootstrap.py handles Windows UTF-8 stdio/ANSI console hardening.
- The bootstrap process includes dual-stack (Happy Eyeballs) connection logic (RFC 8305).
- Hermes Agent version is 0.21.5+3699.g09e6f93.dirty.
- Installation directory: /Users/davec/.hermes/hermes-agent

## Concepts
- bootstrap process
- Happy Eyeballs (RFC 8305)
- UTF-8 stdio hardening
- hermes_cli

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_bootstrap.py`

_Importance: 5 · Confidence: 1_
