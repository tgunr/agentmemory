---
type: discovery
title: carltoncrafted-website skill documentation viewed
description: skill_view returned maintenance guide for carltoncrafted.com
resource: agentmemory://observation/obs_mxm1qkhv_ccd8f4237ec1
tags: ["PHP website maintenance", "Apache virtual host configuration", "Samba mount access", "design gallery preview mode state synchronization", "discovery"]
timestamp: 2026-12-13T16:16:42.307115+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

Viewed the carltoncrafted-website skill documentation, which describes how to maintain the live carltoncrafted.com PHP site. Key details include the production docroot location on pve.local, Apache vhost configuration, Samba mount paths, SSH access requirements, and the design gallery's three-place preview-mode state that must stay in sync. The legacy RapidWeaver site is explicitly called out as not the live docroot to prevent editing the wrong files.

## Facts
- Skill name: carltoncrafted-website, version 1.0.0, author hermes-curator, license MIT
- Production docroot: pve.local /alpha/sites/cc; Apache vhost /etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf with DocumentRoot /alpha/sites/cc
- Samba mount: /Volumes/alpha/sites/cc; SSH: ssh root@10.1.2.1 (root only, no davec home dir)
- Legacy RapidWeaver site at /www/html/cc on pve is NOT the live docroot; verify with grep ServerName|DocumentRoot /etc/apache2/sites-enabled/
- Design library at pve /beta/design/Laser/Panels/Categories, mounted /Volumes/design
- Design gallery is /designs/index.php (~600 lines, untracked in git, copy to /tmp before editing)
- Preview-mode state lives in three places: grid radios input[name=grid-style][data-preview-mode], dialog radios input[name=dialog-style][data-preview-mode], hidden select#previewMode with selected option
- Cards render via update() driven by IntersectionObserver reading mode.value from the hidden select

## Concepts
- PHP website maintenance
- Apache virtual host configuration
- Samba mount access
- design gallery preview mode state synchronization

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/alpha/sites/cc`
- `/designs/index.php`
- `/beta/design/Laser/Panels/Categories`

_Importance: 5 · Confidence: 1_
