---
type: discovery
title: carltoncrafted-website skill details and site layout
description: Skill describing maintenance of carltoncrafted.com including docroot, gallery, and preview state
resource: agentmemory://observation/obs_mxkwab96_13fcc49ca2ca
tags: ["Apache vhost docroot resolution", "PHP design gallery", "Preview-mode state synchronization", "Samba mount access", "discovery"]
timestamp: 2026-12-12T20:56:19.578708+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 6
confidence: 1
---
# Summary

The skill view returned full documentation for maintaining carltoncrafted.com. It clarifies the real production docroot (not the legacy RapidWeaver tree), SSH access, and the design gallery's preview-mode state synchronization across three UI locations. Critical caveat: gallery files are untracked in git, so backups to /tmp are required before editing.

## Facts
- Production docroot is pve.local /alpha/sites/cc, served by Apache vhost /etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf
- Mac/Samba path is /Volumes/alpha/sites/cc; design library at /Volumes/design (pve /beta/design/Laser/Panels/Categories)
- SSH access is root@10.1.2.1 only; /www/html/cc is the OLD RapidWeaver site, not the docroot
- Design gallery is /designs/index.php: one self-contained ~600-line PHP file, untracked in git, copy to /tmp before editing
- Preview-mode state lives in three places: grid radio group, dialog radio group, and hidden select id=previewMode with selected option
- The hidden select is the actual render state; radios only drive checked UI and change() on user input
- Preview styles: original (black on white), gold (gold on black), solid inlay, random inlay
- Inlay color picker visible only for solid/random modes; random color assignment deterministic from per-design seed
- Related skills: samba-mount-access, browser-authentication

## Concepts
- Apache vhost docroot resolution
- PHP design gallery
- Preview-mode state synchronization
- Samba mount access

## Files
- `/designs/index.php`

_Importance: 6 · Confidence: 1_
