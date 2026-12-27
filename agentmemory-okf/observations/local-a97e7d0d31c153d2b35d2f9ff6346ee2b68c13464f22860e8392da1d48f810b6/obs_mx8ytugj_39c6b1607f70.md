---
type: CommandRun
title: SSH command inspects Apache vhosts and PHP config on 10.1.2.1
description: Ran apachectl -S and read .htaccess/.user.ini for carltoncrafted web root via SSH as root
resource: agentmemory://observation/obs_mx8ytugj_39c6b1607f70
tags: ["Apache virtual host configuration", ".htaccess", ".user.ini", "PHP configuration", "SSH remote command execution", "commandrun"]
timestamp: 2026-12-04T12:34:16.051876+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 5
confidence: 1
---
# Summary

An SSH command was run against 10.1.2.1 to inspect Apache virtual host configuration and PHP settings for the carltoncrafted site. The output reveals multiple SSL vhosts on port 443 and both .htaccess and .user.ini files in /var/www/html/cc with PHP limits configured, mostly commented out in .user.ini.

## Facts
- Executed SSH command on root@10.1.2.1 with exit code 0 and no error
- apachectl -S lists port 443 namevhosts: carltoncrafted.com, carltoncreation.com, cloud.polymicro.net, carltontechconsulting.com (with aliases www.carltontechconsulting.com, carltontc.com, www.carltontc.com)
- /var/www/html/cc/.htaccess contains Options -Indexes and commented mod_php5.c/mod_php7.c PHP settings (max_execution_time 200, post_max_size 200M, upload_max_filesize 20M, max_file_uploads 100)
- /var/www/html/cc/.user.ini has commented PHP settings for CGI/FastCGI (max_execution_time 200, post_max_size 200M, upload_max_filesize 20M, max_file_uploads 200)

## Concepts
- Apache virtual host configuration
- .htaccess
- .user.ini
- PHP configuration
- SSH remote command execution

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/var/www/html/cc/.htaccess`
- `/var/www/html/cc/.user.ini`

_Importance: 5 · Confidence: 1_
