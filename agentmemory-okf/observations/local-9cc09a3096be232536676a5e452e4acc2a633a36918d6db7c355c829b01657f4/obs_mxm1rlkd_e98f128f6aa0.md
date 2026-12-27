---
type: Observation
title: Viewed carltoncrafted-website skill documentation
description: skill_view tool returned maintenance guide for carltoncrafted.com
resource: agentmemory://observation/obs_mxm1rlkd_e98f128f6aa0
tags: ["carltoncrafted website maintenance", "PHP design gallery", "Apache vhost DocumentRoot", "Samba mount", "preview mode state management", "observation"]
timestamp: 2026-12-13T16:17:30.349416+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 4
confidence: 1
---
# Summary

The agent retrieved the carltoncrafted-website skill, which documents how to maintain carltoncrafted.com: locate the live docroot, edit PHP pages, and verify production changes. It emphasizes never hand-editing the legacy RapidWeaver tree at /www/html/cc and confirms the design gallery manages preview mode across three UI/state locations that must stay synchronized.

## Facts
- Skill name: carltoncrafted-website, version 1.0.0, author hermes-curator
- Production docroot: pve.local /alpha/sites/cc; Apache vhost /etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf with DocumentRoot /alpha/sites/cc
- Mac path: /Volumes/alpha/sites/cc (Samba share from pve); SSH: root@10.1.2.1 root only
- Design library: pve /beta/design/Laser/Panels/Categories, mounted /Volumes/design
- Legacy /www/html/cc on pve is NOT the live docroot; verify with grep ServerName|DocumentRoot
- Design gallery /designs/index.php is ~600 lines self-contained PHP; untracked in git (?? status)
- Preview mode state lives in THREE places: grid radio group, dialog radio group, hidden select#previewMode; all must agree including selected attribute

## Concepts
- carltoncrafted website maintenance
- PHP design gallery
- Apache vhost DocumentRoot
- Samba mount
- preview mode state management

## Files
- `/alpha/sites/cc`
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/Volumes/alpha/sites/cc`
- `/beta/design/Laser/Panels/Categories`
- `/Volumes/design`
- `/designs/index.php`

_Importance: 4 · Confidence: 1_
