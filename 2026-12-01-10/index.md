---
title: "you@yourname.dev for ₹0 (after Gmail's Send-as change)"
---

# you@yourname.dev for ₹0 (after Gmail's Send-as change)

A custom-domain email looks sharper on a resume or portfolio than a random @gmail.com address. The classic free trick was: Cloudflare Email Routing forwards mail into Gmail, and Gmail's "Send mail as" sends from your domain. Google is ending the second half. Everything below checked 30 Nov 2026.

## What Gmail is changing (official)
Google's help page "Learn about changes to third-party email account support in Gmail" says:
- From **January 2027**, Gmail removes **"Send as" for third-party addresses** on the web and in the mobile apps. Before then, Gmail may restrict new setups.
- **POP fetching** ("Check mail from other accounts") and **Gmailify** are removed too.
- Not affected: Gmail-to-Gmail aliases, Google Workspace "Send as", IMAP/POP access to Gmail from other apps, and **auto-forwarding into Gmail**.

So receiving into Gmail keeps working; sending from your domain needs another route.

## Step 1: a free domain
GitHub Student Developer Pack (https://education.github.com/pack):
- **Name.com**: a free domain from 25+ extensions such as .live, .studio, .software, .app and .dev.
- **Namecheap**: 1 year of a .me domain. **.TECH**: one .tech domain free for 1 year.
Check the renewal price before you pick one.

## Step 2: receive with Cloudflare Email Routing (free)
Docs: https://developers.cloudflare.com/email-routing/ (available on Free and Paid plans).
1. Add your domain to Cloudflare and switch your registrar's nameservers to Cloudflare. Email Routing needs Cloudflare DNS.
2. Dashboard: Compute > Email Service > Email Routing > Onboard Domain. Cloudflare adds the MX, SPF and DKIM records.
3. Destination Addresses: add your Gmail and click the verification link.
4. Routing Rules: create `you@yourname.dev` → your Gmail.
5. Test from another account (check spam too).
Limits: 200 routing rules per domain, 200 destination addresses per account, 25 MiB per inbound message.

Note: Cloudflare's own Email Sending only reaches verified destination addresses on the Workers Free plan; sending to anyone needs Workers Paid (from $5/month).

## Step 3: send with Resend's free SMTP
Pricing: https://resend.com/pricing. Free plan: 3,000 emails/month, 100 emails/day, SMTP relay included.
1. Sign up, add and verify your domain in Resend (it gives you DNS records to add in Cloudflare). Resend recommends a sending subdomain for reputation.
2. Create an API key.
3. SMTP settings (https://resend.com/docs/send-with-smtp): host `smtp.resend.com`, port 465 or 587, username `resend`, password = your API key.

## Step 4: one inbox in Thunderbird
**Thunderbird** (https://www.thunderbird.net/) is free and open source, on Windows, macOS, Linux and Android.
1. Add your Gmail account (reading mail via IMAP still works).
2. Account Settings > Manage Identities: add `you@yourname.dev` as an identity, with Resend as its outgoing (SMTP) server.
3. Reply from that identity when a mail comes to your domain address.

Keep this for real conversations (recruiters, open-source, freelance), not bulk mail: 100 emails a day is the cap.

## Sources (checked 30 Nov 2026)
- https://support.google.com/mail/answer/17101213
- https://support.google.com/mail/answer/22370
- https://support.google.com/mail/answer/16604719
- https://education.github.com/pack
- https://developers.cloudflare.com/email-routing/
- https://developers.cloudflare.com/email-routing/get-started/enable-email-routing/
- https://developers.cloudflare.com/email-routing/limits/
- https://developers.cloudflare.com/email-service/platform/pricing/
- https://resend.com/pricing
- https://resend.com/docs/send-with-smtp
- https://resend.com/docs/dashboard/domains/introduction
- https://www.thunderbird.net/

---

Found this useful? Follow [@souradip.sh](https://www.instagram.com/souradip.sh/) for one builder tool a day.
