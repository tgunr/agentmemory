---
type: discovery
title: Apache vhost cert mismatch and empty cert SAN on node.polymicro.net
description: SSH inspection of davec@10.1.2.1 Apache config and Let's Encrypt cert
resource: agentmemory://observation/obs_mtr4xpue_aa691609ed65
tags: ["Apache virtual host", "Let's Encrypt certificate", "SSL certificate mismatch", "reverse proxy", "ProxyPassReverse", "discovery"]
timestamp: 2026-09-07T11:06:16.198900+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 7
confidence: 1
---
# Summary

Inspection of the remote Apache setup revealed that the HTTPS vhost for node.polymicro.net is serving the certificate for carltoncreation.com, a clear domain/cert mismatch that would cause browser trust errors. The openssl SAN query returned nothing, suggesting the referenced cert file may be missing or malformed (errors were suppressed). Both /var/www/html and /www/html exist as separate real directories with identical metadata, and both vhost configs use an http:// ProxyPassReverse against an https front-end.

## Facts
- /var/www/html and /www/html both exist as real directories (not symlinks), owned by www-data:www-data, 9 entries each, same mtime Sep 5 06:10
- readlink -f /var/www/html returns /var/www/html (not a symlink)
- openssl SAN grep on /etc/letsencrypt/live/carltoncreation.com/fullchain.pem returned no output (cert may be missing or lack SAN extension; stderr suppressed)
- node.conf (*:80) for node.polymicro.net proxies to http://10.1.1.1:9000/ and redirects to HTTPS
- node-le-ssl.conf (*:443) for node.polymicro.net proxies to http://10.1.1.1:9000/ but uses SSLCertificateFile/KeyFile from /etc/letsencrypt/live/carltoncreation.com/ — a different domain than the vhost ServerName
- ProxyPassReverse in both configs uses http://node.polymicro.net/ (scheme mismatch with https proxying)

## Concepts
- Apache virtual host
- Let's Encrypt certificate
- SSL certificate mismatch
- reverse proxy
- ProxyPassReverse

## Files
- `/etc/apache2/sites-enabled/node.conf`
- `/etc/apache2/sites-enabled/node-le-ssl.conf`
- `/etc/letsencrypt/live/carltoncreation.com/fullchain.pem`

_Importance: 7 · Confidence: 1_
