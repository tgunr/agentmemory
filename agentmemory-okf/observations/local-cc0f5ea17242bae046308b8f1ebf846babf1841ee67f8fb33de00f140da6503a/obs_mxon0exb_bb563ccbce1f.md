---
type: discovery
title: Admin Section Deployment and Architecture Summary
description: Deployment of the admin management system for carltoncrafted.com
resource: agentmemory://observation/obs_mxon0exb_bb563ccbce1f
tags: ["Admin dashboard architecture", "Role-based access control", "Server-side rendering", "marks.json visibility control", "out-of-webroot configuration", "discovery"]
timestamp: 2026-12-15T11:47:45.935300+00:00
source: agentmemory
session_id: local-cc0f5ea17242bae046308b8f1ebf846babf1841ee67f8fb33de00f140da6503a
importance: 8
confidence: 1
---
# Summary

The admin section has been successfully deployed to the carltoncrafted.com site. The system includes a secure login flow, an admin bar for authenticated users, and a dashboard for managing section visibility via marks.json. Deployment included patching both legacy PHP files and static HTML pages.

## Facts
- Admin files located in /alpha/sites/cc/admin/ (index.php, login.php, logout.php, admin-lib.php, etc.)
- Sensitive configuration and marks data stored outside webroot in /alpha/sites/cc-admin/
- Initial admin password is stored on PVE at /root/cc-admin-initial-password.txt (must be rotated and deleted)
- Admin bar is server-rendered on PHP pages and cookie-gated via JS on static pages
- Marks enforcement uses marks.json to control file visibility
- Dashboard supports 7 sections: about, coming-soon, contact, designs, home, signs, wall

## Concepts
- Admin dashboard architecture
- Role-based access control
- Server-side rendering
- marks.json visibility control
- out-of-webroot configuration

## Files
- `/alpha/sites/cc/admin/index.php`
- `/alpha/sites/cc/admin/admin-lib.php`
- `/alpha/sites/cc/admin/login.php`
- `/alpha/sites/cc-admin/marks.json`
- `/alpha/sites/cc-admin/config.php`
- `/Users/davec/.hermes/kanban/workspaces/t_40e732e3/ADMIN-README.md`

_Importance: 8 · Confidence: 1_
