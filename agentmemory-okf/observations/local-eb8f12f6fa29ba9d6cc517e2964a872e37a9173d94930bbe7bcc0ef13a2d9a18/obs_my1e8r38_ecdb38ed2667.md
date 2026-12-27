---
type: CommandRun
title: Searched Hermes config and files for Amazon references
description: Found existing amazon-access plugin and skill directories
resource: agentmemory://observation/obs_my1e8r38_ecdb38ed2667
tags: ["Hermes plugins", "Amazon integration", "filesystem search", "commandrun"]
timestamp: 2026-12-24T10:03:18.692453+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 3
confidence: 1
---
# Summary

The search did not surface Amazon configuration in the checked Hermes files, but it identified existing amazon-access plugin and skill directories under ~/.hermes. This indicates Amazon integration assets are already present and may be the relevant integration points to inspect next.

## Facts
- The command completed successfully with exit code 0.
- No Amazon matches were shown from ~/.hermes/config.yaml.
- Installed plugins include agentmemory_observer, cua-spaces, elevenlabs-music, fast-jev, google, hermes-mobile-app-connector, homeassistant, image_gen, kanban-empowered, and kanban-graph.
- Found /home/davec/.hermes/amazon-access.
- Found /home/davec/.hermes/skills/integrations/amazon-access.

## Concepts
- Hermes plugins
- Amazon integration
- filesystem search

## Files
- `/home/davec/.hermes/amazon-access`
- `/home/davec/.hermes/skills/integrations/amazon-access`

_Importance: 3 · Confidence: 1_
