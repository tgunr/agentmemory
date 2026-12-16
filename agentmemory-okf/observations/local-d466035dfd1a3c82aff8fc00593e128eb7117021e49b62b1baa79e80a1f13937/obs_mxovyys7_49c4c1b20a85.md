---
type: discovery
title: Inspect Hermes mail delivery and configuration
description: Exploring mail subsystem files and database state
resource: agentmemory://observation/obs_mxovyys7_49c4c1b20a85
tags: ["SQLite database inspection", "mail delivery subsystem", "Hermes cron", "YAML configuration", "discovery"]
timestamp: 2026-12-15T15:58:34.903511+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 4
confidence: 1
---
# Summary

The user inspected the local mail delivery system (Hermes) to verify recent mail activity and configuration. This included checking the directory contents, querying the delivery SQLite database, and searching the YAML configuration for mail-related keys.

## Facts
- ~/bin/mail/ contains config.mc and an update script
- Hermes uses SQLite for delivery tracking at ~/.hermes/cron/deliveries.db
- The deliveries database contains tables 'deliveries' and 'delivery_tombstones'
- Recent deliveries show status 'delivered' with timestamps from 2026-12-15
- ~/.hermes/config.yaml contains DOCMOST_EMAIL: davec@mac.com

## Concepts
- SQLite database inspection
- mail delivery subsystem
- Hermes cron
- YAML configuration

## Files
- `~/bin/mail/config.mc`
- `~/.hermes/cron/deliveries.db`
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
