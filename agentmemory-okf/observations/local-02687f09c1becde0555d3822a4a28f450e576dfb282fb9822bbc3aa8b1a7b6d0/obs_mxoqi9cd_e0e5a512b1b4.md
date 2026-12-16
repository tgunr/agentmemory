---
type: discovery
title: Project Structure and Dependency Inspection
description: Exploring /only and /Shine directories
resource: agentmemory://observation/obs_mxoqi9cd_e0e5a512b1b4
tags: ["Vite", "Kysely", "Better-auth", "PHP", "TypeScript", "Postgres (pglite)", "discovery"]
timestamp: 2026-12-15T13:25:37.357466+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 4
confidence: 1
---
# Summary

The agent inspected two distinct directories to understand the workspace context. One is a modern TypeScript/Vite application, while the other is a PHP-based application, suggesting a hybrid or transitioning environment.

## Facts
- /only is a Vite-based TypeScript project named 'app-builder-workspace'.
- Key dependencies include better-auth, kysely, @electric-sql/pglite, and radix-ui components.
- The project uses custom scripts for environment setup (scripts/with-app-env.mjs) and database migrations (scripts/migrate.mjs).
- /Shine appears to be a legacy or separate PHP-based application containing files like index.php, login.php, and various .php scripts.

## Concepts
- Vite
- Kysely
- Better-auth
- PHP
- TypeScript
- Postgres (pglite)

## Files
- `/Volumes/www/html/only/package.json`
- `/Volumes/www/html/Shine/index.php`

_Importance: 4 · Confidence: 1_
