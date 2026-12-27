---
type: file_edit
title: Updated network-infrastructure skill with Apache/php-fpm/DHCP guidance
description: Patched the network-infrastructure skill document with hosting operational rules
resource: agentmemory://observation/obs_mx8zxprs_56b4fe4053a4
tags: ["Apache vhost configuration", "php-fpm open_basedir", "Apache Alias directive", "Debian server administration", "skill documentation update", "file_edit"]
timestamp: 2026-12-04T13:05:16.216216+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 5
confidence: 1
---
# Summary

A skill_manage patch updated the network-infrastructure skill with operational rules for the Debian/Apache host covering vhost verification, Alias-based serving, and php-fpm open_basedir pitfalls. The change was applied successfully and prepares the skill for upcoming DHCP/DNS configuration work.

## Facts
- skill_manage patch on skill "network-infrastructure" succeeded: 1 operation applied, no errors
- Documented that the Debian/Apache host serves sites from Apache + php-fpm at /alpha/sites/* and /var/www/html/*
- Rule: verify the live vhost with apachectl -S and read sites-enabled, not sites-available; an enabled entry can be a regular file that silently diverged from a stale sites-available source
- Prove the real docroot with a probe: drop a unique marker file in each candidate root and curl https://<host>/<marker>; carltoncrafted.com's 443 vhost (a plain file) serves /alpha/sites/cc while sites-available claims /var/www/html/cc
- Serve files outside the docroot with an Alias (e.g. Alias /panels /some/path) plus a <Directory "/some/path"> block with Require all granted; Apache rejects mixed Options -Indexes FollowSymLinks — every option must carry a +/- prefix, e.g. Options -Indexes +FollowSymLinks
- php-fpm open_basedir gates PHP reads even after the docroot check; pool config is /etc/php/8.2/fpm/pool.d/www.conf; a php -r file_get_contents probe can falsely pass because CLI php has no open_basedir, so verify through the served page; add the missing path then systemctl reload php8.2-fpm
- Inserted this content before the "## DHCP Server & DNS Configuration" heading

## Concepts
- Apache vhost configuration
- php-fpm open_basedir
- Apache Alias directive
- Debian server administration
- skill documentation update

## Files
- `network-infrastructure`

_Importance: 5 · Confidence: 1_
