---
title: "Services"
description: "Fixed-scope checks for small business websites and servers. Lead form before ads, server health, email spoofing and spam. $120 per hour, written report."
---

I check and fix websites and servers for small businesses that don't have their own IT person. You tell me what worries you. I check it, fix what can be fixed on the spot, and leave you a written report. Remote anywhere, or on-site in the Bay Area.

| Check | You need it if | Usually | Cost |
|---|---|---|---|
| [Lead form before ads](#lead-form-check-before-ads-go-live) | you're about to pay for clicks that land on a form | 3 to 5 hours | $360 to $600 |
| [Server health](#server-health-check) | a server runs your site or office, and nobody watches it | 2 to 3 hours | $240 to $360 |
| [Email spoofing and spam](#can-someone-send-email-as-your-company) | quotes and invoices go out from your own domain | 1 to 2 hours | $120 to $240 |

The rate is $120 per hour. I give you the hours before I start and don't go over them without asking.

After a check, I can keep watching it for you with [monthly care](#monthly-care).

## Lead form check before ads go live

Ads keep spending money when the form behind them is broken. Usually nobody notices until the phone gets quiet.

I follow a lead from the ad click to your inbox and CRM, and test each step instead of reading the settings.

- Spam protection and rate limits, with a test that shows they really block
- Redirects (http to https, www to the main domain) that keep the ad parameters, so you can see which ad brought the lead
- The team notification and the auto-reply to the customer, and whether they land in spam
- What happens to a lead when the CRM or the email service is down
- Monitoring of the form itself, not only the homepage
- Page speed on a phone

[What this looked like on a real site](/posts/before-the-ads-go-live/)

## Server health check

A server that runs for years without attention usually fails on something small, like a full disk or a backup that stopped months ago.

- Disk space, what fills it, and a cleanup that won't delete what you need
- Whether backups run, and whether a file can actually be restored from them
- Logs, pending security updates, open ports
- Monitoring and alerts, and who gets them
- For Docker, old images and build cache, and which containers can reach which

[An example of the kind of thing I find](/posts/container-network-isolation/)

## Can someone send email as your company?

If your domain has no SPF, DKIM and DMARC, anyone can send a fake invoice that looks like it came from you. If they're set up wrong, your own quotes may go to spam.

- SPF, DKIM and DMARC, and whether DMARC reports really reach someone
- DNSSEC, CAA records and the certificate
- When the domain expires, and whether it renews on its own

I fix the records with you, or write down exactly what your IT or hosting provider needs to change.

## Monthly care

A check shows the state on one day. Things break later, usually at night or on a weekend. With monthly care I watch your site and server, and when something goes wrong, I find out first, not your customers.

- Monitoring of the site and of the form itself, with alerts coming to me
- A heartbeat from the server, so a dead server is noticed too, not only a slow one
- Security updates every month, and disk cleanup that runs on its own
- A restore test from the backup every month, not only "the backup ran"
- Domain and certificate expiry dates, so nothing runs out by surprise
- A short monthly report with what happened and what I did

From $800 a month, with 4 hours of work included. Extra hours are $120. It starts after one of the checks above, so I know the system before I'm responsible for it. Month to month, no long contract.

## How it works

1. You write a few lines about the site or server and what worries you.
2. I reply by email, or we have a short call if you prefer. Nothing is paid at this step. I tell you which check fits and how many hours it takes. If it isn't something I'd do well, I say so.
3. You give me access. For a check, read-only access is usually enough. I don't change anything without telling you first.
4. I do the check, fix what we agreed on, and send the report.

## What you get

A short report in plain English. What I checked, what I found with the evidence (command output, test results, screenshots), what I fixed, and what is still a risk, most important first. If more work is needed, I quote it in writing at a fixed price, or we move on to monthly care. You're free to take the report to whoever you already work with.

## What I don't do

Windows desktops and WordPress sites. I'm happy to tell you who to ask.

## About me

I've worked as an engineer for a long time, mostly on infrastructure and backend. I write up my work on this blog, with real numbers. I don't name clients unless they say it's OK, and I don't publish a problem before it's fixed.

## Contact

Email [me@troshenkov.dev](mailto:me@troshenkov.dev?subject=Check%20request) or message me on [LinkedIn](https://linkedin.com/in/troshenkov-d). I answer within one working day.
