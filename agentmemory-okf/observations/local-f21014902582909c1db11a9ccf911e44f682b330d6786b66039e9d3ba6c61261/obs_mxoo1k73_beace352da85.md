---
type: discovery
title: Skill discovery: carltoncrafted-website
description: Metadata and architectural details for carltoncrafted.com maintenance
resource: agentmemory://observation/obs_mxoo1k73_beace352da85
tags: ["PHP website maintenance", "Apache vhost configuration", "Samba mount", "State synchronization", "IntersectionObserver", "discovery"]
timestamp: 2026-12-15T12:16:39.039657+00:00
source: agentmemory
session_id: local-f21014902582909c1db11a9ccf911e44f682b330d6786b66039e9d3ba6c61261
importance: 7
confidence: 1
---
# Summary

The agent retrieved the specialized skill definition for managing the carltoncrafted.com website. This provides critical information on the actual production docroot, avoids legacy RapidWeaver directories, and outlines the complex state management for the design gallery.

## Facts
- Production docroot is pve.local `/alpha/sites/cc`
- Apache vhost config is at `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- Samba mount for local editing is `/Volumes/alpha/sites/cc`
- SSH access is via `ssh root@10.1.2.1` (root only)
- Design library is at `/beta/design/Laser/Panels/Categories` on pve
- The gallery `designs/index.php` is a self-contained file with inline CSS/JS and is not tracked by git
- Preview mode state is managed by three synchronized elements: grid radios, dialog radios, and a hidden select

## Concepts
- PHP website maintenance
- Apache vhost configuration
- Samba mount
- State synchronization
- IntersectionObserver

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/alpha/sites/cc`
- `/Volumes/alpha/sites/cc`
- `/designs/index.php`

_Importance: 7 · Confidence: 1_
