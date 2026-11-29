---
title: "Bots are scanning your project: 5 free checks for tonight"
---

# Bots are scanning your project: 5 free checks for tonight

If your project runs on a VPS or a free cloud VM with a public IP, automated scanners probe it constantly for open ports, old software and weak logins. These 5 checks are free and take under an hour.

## Why now
On 18 Nov 2026 nginx released 1.31.9 (mainline) and 1.30.7 (stable), fixing 10 security issues. Two of them are HTTP/2 bugs: CVE-2026-123007 (HTTP/2 flow control) and CVE-2026-123633 (HTTP/2 use-after-free). Wiz Research rated both critical (CVSS 4.0: 9.2) and demonstrated remote code execution; both need HTTP/2 enabled. On 23 Nov nginx shipped 1.31.10 / 1.30.8 with one more fix (TLS 1.3 early data CPU usage).

## 1. Update nginx and your packages
```
nginx -v
sudo apt update && sudo apt upgrade
sudo systemctl reload nginx
```
- Upstream fixed versions: **1.30.7+** or **1.31.9+** (latest: 1.30.8 / 1.31.10). Distro packages (Ubuntu/Debian) may backport fixes with an older version number, so check your distro's security notice.
- Can't upgrade yet? Wiz's mitigation: `http2 off;` in the affected server blocks (nginx 1.25.1+) and remove `http2` from `listen` lines, then reload. Turn it back on after upgrading.

## 2. Let GitHub watch your repo
- **Dependabot alerts**: repo → Settings → Security and quality → Advanced Security → Dependabot alerts → Enable. Included in all GitHub plans.
- **Secret scanning**: runs automatically for free on public repositories.
- If a key ever leaked, revoke and rotate it first; deleting the commit is not enough.

## 3. Close ports, SSH keys only
```
sudo ufw allow ssh
sudo ufw allow 80,443/tcp
sudo ufw enable
sudo ufw status verbose
```
- ufw is disabled by default on Ubuntu. Allow SSH *before* enabling or you lock yourself out.
- Make a key on your laptop: `ssh-keygen -t ed25519`, then `ssh-copy-id user@your-server`. Test a key login in a new terminal.
- In `/etc/ssh/sshd_config` set `PasswordAuthentication no` (the default is yes) and keep `PermitRootLogin` at `prohibit-password` or `no`. Then `sudo systemctl reload ssh`.

## 4. Put it behind Cloudflare (Free plan)
- https://www.cloudflare.com/plans/free/ : $0/month. Includes unmetered DDoS protection, Universal SSL, CDN, WAF and the Free Managed Ruleset.
- Add your domain, switch nameservers, turn the orange-cloud proxy on for your A record.

## 5. Grade your headers and TLS
- **Mozilla HTTP Observatory** (https://developer.mozilla.org/en-US/observatory): checks security headers and config: CSP, HSTS, redirects, cookies, Referrer-Policy. Scan history is public.
- **Qualys SSL Labs Server Test** (https://www.ssllabs.com/ssltest/): free deep analysis of your TLS setup, graded A+ to F.

## Sources (checked 29 Nov 2026)
- https://nginx.org/en/security_advisories.html
- https://nginx.org/en/CHANGES
- https://nginx.org/en/download.html
- https://wiz.io/blog/nginx-http2-rce-vulnerabilities
- https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning
- https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security
- https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/secure-your-dependencies/configure-dependabot-alerts
- https://ubuntu.com/server/docs/how-to/security/firewalls/
- https://man.openbsd.org/sshd_config
- https://www.cloudflare.com/plans/network-cdn/
- https://developer.mozilla.org/en-US/observatory/docs/faq
- https://www.ssllabs.com/ssltest/

---

Found this useful? Follow [@souradip.sh](https://www.instagram.com/souradip.sh/) for one builder tool a day.
