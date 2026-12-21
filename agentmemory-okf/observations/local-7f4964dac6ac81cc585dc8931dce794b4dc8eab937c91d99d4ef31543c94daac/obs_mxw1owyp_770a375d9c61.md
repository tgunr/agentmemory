---
type: file_write
title: Opportunity scanner example configuration written
description: YAML config with Reddit and web sources, keyword filters, and global run settings
resource: agentmemory://observation/obs_mxw1owyp_770a375d9c61
tags: ["YAML configuration", "Reddit scraping", "keyword filtering", "rate limiting", "deduplication window", "environment variable secrets", "file_write"]
timestamp: 2026-12-20T16:13:06.913215+00:00
source: agentmemory
session_id: local-7f4964dac6ac81cc585dc8931dce794b4dc8eab937c91d99d4ef31543c94daac
importance: 4
confidence: 1
---
# Summary

An example YAML configuration for an opportunity scanner was written, defining global run settings and a list of data sources. The config scrapes five manufacturing/maker-focused Reddit subreddits with keyword include/exclude filters, plus disabled placeholder web sources. It emphasizes security by prohibiting literal secrets and referencing environment variable names instead.

## Facts
- Config version: 1
- Global settings: timezone America/Chicago, run_hour 7, output_dir ~/opportunities, max_items_per_source 25, rate_limit_delay_seconds 2.5, dedupe_window_days 30
- Five Reddit sources configured: lasercutting, CNC, signshop, cabinetry, woodworking — all enabled
- Three placeholder web sources present but disabled (example RSS, blog, forum)
- Validation command: python -m opportunity_scanner config.yaml
- Config explicitly contains NO secrets; credential env var names go in auth_env, never values
- Content was truncated mid-file at the Topic section

## Concepts
- YAML configuration
- Reddit scraping
- keyword filtering
- rate limiting
- deduplication window
- environment variable secrets

## Files
- `config.yaml`

_Importance: 4 · Confidence: 1_
