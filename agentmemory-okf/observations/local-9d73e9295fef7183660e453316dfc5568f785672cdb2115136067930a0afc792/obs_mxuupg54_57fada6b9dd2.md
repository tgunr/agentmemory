---
type: CommandRun
title: Searched for 'amazon-access' dir; listed Hermes integration skills
description: find over common home dirs returned no matches; ~/.hermes/skills/integrations contains 7 skill folders
resource: agentmemory://observation/obs_mxuupg54_57fada6b9dd2
tags: ["Hermes skills directory", "integration skills", "filesystem search", "amazon-access", "commandrun"]
timestamp: 2026-12-19T20:09:48.280592+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 3
confidence: 1
---
# Summary

A terminal search for an 'amazon-access' directory across ~/.hermes, ~/sources, ~/projects, ~/Downloads, and ~/Documents (maxdepth 6) returned nothing. Listing ~/.hermes/skills/integrations revealed seven existing integration skills, none of which is amazon-access. This suggests an amazon-access skill/directory does not exist yet and would need to be created alongside the listed integrations.

## Facts
- Command: find ~/.hermes ~/sources ~/projects ~/Downloads ~/Documents -maxdepth 6 -name 'amazon-access' -type d 2>/dev/null | head
- No directories named 'amazon-access' were found in any of the searched paths
- Second command: ls ~/.hermes/skills/integrations 2>/dev/null | head -20
- Output of second command: api-access, google-business-profile, kilo-agentmemory-integration, kilo-code-integration, mcp-oauth-login, model-access-delegation, telegram-bots
- Exit code 0; no error; duration 5467 ms

## Concepts
- Hermes skills directory
- integration skills
- filesystem search
- amazon-access

## Files
- `~/.hermes/skills/integrations/api-access`
- `~/.hermes/skills/integrations/google-business-profile`
- `~/.hermes/skills/integrations/kilo-agentmemory-integration`
- `~/.hermes/skills/integrations/kilo-code-integration`
- `~/.hermes/skills/integrations/mcp-oauth-login`
- `~/.hermes/skills/integrations/model-access-delegation`
- `~/.hermes/skills/integrations/telegram-bots`

_Importance: 3 · Confidence: 1_
