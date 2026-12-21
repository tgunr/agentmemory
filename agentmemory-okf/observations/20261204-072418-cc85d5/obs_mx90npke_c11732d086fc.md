---
type: file_write
title: Created deploy script with backup and rollback
description: Deploys new index.php and Apache TLS vhost config with validation and rollback
resource: agentmemory://observation/obs_mx90npke_c11732d086fc
tags: ["deployment script", "Apache vhost configuration", "PHP syntax validation", "graceful reload", "backup and rollback", "file_write"]
timestamp: 2026-12-04T13:25:29.006571+00:00
source: agentmemory
session_id: 20261204_072418_cc85d5
importance: 6
confidence: 1
---
# Summary

Created a deployment script that backs up the current PHP page and Apache TLS vhost, installs new files, validates Apache config, and gracefully reloads or restores the originals on failure. This reduces the risk of a bad config or broken site during deployment.

## Facts
- Wrote a 752-byte verified deploy script at /Users/davec/.hermes/cache/scratch/gallery-work/deploy.sh
- Script uses set -eu, hostname, and a timestamp to create a backup directory named /root/gallery-backup-$stamp
- Backs up /alpha/sites/cc/designs/index.php and /etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf before replacement
- Installs /root/index.php to /alpha/sites/cc/designs/index.php and /root/carltoncrafted.com-le-ssl.conf to /etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf with mode 644
- Runs php -l on /root/index.php, then apachectl configtest; success triggers apachectl graceful, failure restores backups and exits 1

## Concepts
- deployment script
- Apache vhost configuration
- PHP syntax validation
- graceful reload
- backup and rollback

## Files
- `/Users/davec/.hermes/cache/scratch/gallery-work/deploy.sh`
- `/root/index.php`
- `/root/carltoncrafted.com-le-ssl.conf`
- `/alpha/sites/cc/designs/index.php`
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`

_Importance: 6 · Confidence: 1_
