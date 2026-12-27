---
type: CommandRun
title: SSH inspection of Apache vhost and site directory for carltoncrafted.com
description: Remote command run as root@10.1.2.1
resource: agentmemory://observation/obs_mx8yvcyq_a59a180f133a
tags: ["Apache virtual host", "PHP-FPM proxy", "Let's Encrypt ACME challenge", "SSH remote inspection", "commandrun"]
timestamp: 2026-12-04T12:35:26.690504+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 5
confidence: 1
---
# Summary

An SSH command inspected the Apache :80 virtual host and the /alpha/sites/cc directory on host 10.1.2.1. The vhost serves carltoncrafted.com with PHP-FPM 8.2, offloads SSL to a Mikrotik router, and allows ACME challenge access. The site directory contains a PHP application with standard page, resource, and asset subdirectories.

## Facts
- SSH command executed on 10.1.2.1 to print Apache sites-enabled vhost and list /alpha/sites/cc/
- VirtualHost *:80 for carltoncrafted.com with DocumentRoot /var/www/html/cc
- PHP files proxied to unix:/run/php/php8.2-fpm.sock via SetHandler
- SSL handled by Mikrotik router; no Apache redirect configured
- Let's Encrypt .well-known/acme-challenge bypassed with RewriteRule ^ - [L]
- /alpha/sites/cc/ contains index.php, .htaccess, test.php, test_php.php, sitemap.xml, .user.ini and directories files/, oauth/, pages/, resources/, rw_common/, signs/, wall/
- Exit code 0, duration 350 ms, no error

## Concepts
- Apache virtual host
- PHP-FPM proxy
- Let's Encrypt ACME challenge
- SSH remote inspection

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com`
- `/alpha/sites/cc/`

_Importance: 5 · Confidence: 1_
