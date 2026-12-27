---
type: discovery
title: Viewed carltoncrafted-website skill documentation
description: skill_view tool returned maintenance guide for carltoncrafted.com
resource: agentmemory://observation/obs_mxkxvr5c_c2d5111b1b6f
tags: ["website maintenance skill", "Apache virtual host configuration", "PHP design gallery", "carltoncrafted", "discovery"]
timestamp: 2026-12-12T21:40:59.568540+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the carltoncrafted-website skill documentation describing how to maintain and deploy carltoncrafted.com. It specifies the production docroot location, Apache configuration, SSH access, and warns that the legacy RapidWeaver site at /www/html/cc is not the live docroot. The design gallery is a self-contained PHP file with preview mode state spread across three UI elements that must stay in sync.

## Facts
- Tool: skill_view, skill name: carltoncrafted-website, duration: 149ms, status: ok, success: true
- Production docroot: pve.local `/alpha/sites/cc`; Apache vhost: `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf` (DocumentRoot /alpha/sites/cc)
- SSH access: `ssh root@10.1.2.1` (pve; root only); Mac Samba path: `/Volumes/alpha/sites/cc`
- Legacy RapidWeaver site at `/www/html/cc` on pve is NOT the docroot; verify with grep for ServerName|DocumentRoot before editing
- Design gallery is `/designs/index.php` (~600 lines, untracked in git); preview mode state lives in three places that must agree
- Design library: pve `/beta/design/Laser/Panels/Categories`, mounted `/Volumes/design`
- Tags: website, php, carltoncrafted, gallery, apache; related skills: samba-mount-access, browser-authentication

## Concepts
- website maintenance skill
- Apache virtual host configuration
- PHP design gallery
- carltoncrafted

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/alpha/sites/cc`
- `/designs/index.php`

_Importance: 5 · Confidence: 1_
