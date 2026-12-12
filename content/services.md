---
title: "Services"
description: "I run servers, email, domains and websites for small companies with no DevOps person. Monthly plans from $150, or a one-time check with a written report."
---

I run the servers, email, domains and websites of small companies that don't have their own DevOps or IT person. You pay monthly. I keep it working, I find out first when something breaks, and once a month you get a short report of what happened and what I did. Remote anywhere, or on-site in the Bay Area.

| Plan | For | Cost |
|---|---|---|
| [Watch](#watch) | you want someone to notice before your customers do | $150 a month per system |
| [Care](#care) | you want someone to notice and to fix it | from $800 a month, 4 hours included |
| [Ops](#ops) | you want a part-time DevOps person | from $2,000 a month, 16 hours included |

Month to month, no long contract. If you first want to know where you stand, start with a [one-time check](#one-time-checks). If your site is on a CMS you don't want to keep, I can [move it](#moving-a-site-off-a-cms).

## Watch

Things break at night or on a weekend, and usually the customer finds out first. With Watch, the alerts come to me.

A system is one server, or one site with its domain and email records.

- Monitoring of the site, the server and the lead form itself, not only the homepage
- A heartbeat from the server, so a dead server is noticed too, not only a slow one
- Domain and certificate expiry dates, so nothing runs out by surprise
- Your email records (SPF, DKIM, DMARC), and the DMARC reports read by a person
- A short monthly report with what happened

When something goes wrong I tell you what it is and what it would take to fix. Fixes are not included in Watch. I quote them, or do them at $120 an hour if you say go.

## Care

Everything in Watch, and I fix what breaks.

- Security updates every month, and disk cleanup that runs on its own
- A restore test from the backup every month, not only "the backup ran"
- Deploys that roll back on their own when the new version fails its health check
- Who can log in (SSH keys, VPN accounts, admin panels), and removing people who left
- 4 hours of work a month included; extra hours are $120

Care starts after one of the checks below, so I know the system before I'm responsible for it.

## Ops

Everything in Care, with 16 hours a month for the work a DevOps person would do, such as the deploy pipeline, a new environment, a move between providers, the cloud bill, or getting ready for a security review.

You get one person who knows your setup, for less than a part-time hire. Extra hours are $120. Like Care, it starts after a check.

## One-time checks

A check shows the state on one day. You get a written report, and what can be fixed on the spot is fixed. The rate is $120 per hour. I give you the hours before I start and don't go over them without asking.

| Check | You need it if | Usually | Cost |
|---|---|---|---|
| [Server health](#server-health-check) | a server runs your product or site, and nobody watches it | 2 to 3 hours | $240 to $360 |
| [Email spoofing and spam](#can-someone-send-email-as-your-company) | quotes and invoices go out from your own domain | 1 to 2 hours | $120 to $240 |
| [Lead form before ads](#lead-form-check-before-ads-go-live) | you're about to pay for clicks that land on a form | 3 to 5 hours | $360 to $600 |

### Server health check

A server that runs for years without attention usually fails on something small, like a full disk or a backup that stopped months ago.

- Disk space, what fills it, and a cleanup that won't delete what you need
- Whether backups run, and whether a file can actually be restored from them
- Logs, pending security updates, open ports
- Monitoring and alerts, and who gets them
- For Docker, old images and build cache, and which containers can reach which

[An example of the kind of thing I find](/posts/container-network-isolation/)

### Can someone send email as your company?

If your domain has no SPF, DKIM and DMARC, anyone can send a fake invoice that looks like it came from you. If they're set up wrong, your own quotes may go to spam.

- SPF, DKIM and DMARC, and whether DMARC reports really reach someone
- DNSSEC, CAA records and the certificate
- When the domain expires, and whether it renews on its own

I fix the records with you, or write down exactly what your IT or hosting provider needs to change.

### Lead form check before ads go live

Ads keep spending money when the form behind them is broken. Usually nobody notices until the phone gets quiet.

I follow a lead from the ad click to your inbox and CRM, and test each step instead of reading the settings.

- Spam protection and rate limits, with a test that shows they really block
- Redirects (http to https, www to the main domain) that keep the ad parameters, so you can see which ad brought the lead
- The team notification and the auto-reply to the customer, and whether they land in spam
- What happens to a lead when the CRM or the email service is down
- Monitoring of the form itself, not only the homepage
- Page speed on a phone

[What this looked like on a real site](/posts/before-the-ads-go-live/)

## Moving a site off a CMS

If your site runs on WordPress or another CMS, and the updates, plugins and break-ins have become a job of their own, I can move it to Node.js or another platform that needs less looking after.

- The same pages and the same addresses, with redirects for anything that moves, so search results keep working
- Forms, analytics and ad tags carried over and tested
- A way for you to edit text without a developer, if you need one
- The old site kept until the new one has run for a while

From $3,000 for a site of up to 15 pages. Larger sites are quoted in writing after I've looked at them. After the move the site can go on Watch or Care like anything else.

## How it works

1. You write a few lines about what you run and what worries you.
2. I reply by email, or we have a short call if you prefer. Nothing is paid at this step. I tell you which plan or check fits. If it isn't something I'd do well, I say so.
3. You give me access. For Watch and for a check, read-only access is usually enough. I don't change anything without telling you first.
4. For Watch, I set up the monitoring and send you the first report. For a check, I do the check, fix what we agreed on, and send the report.

## What you get

Every check ends with a short report in plain English. What I checked, what I found with the evidence (command output, test results, screenshots), what I fixed, and what is still a risk, most important first. If more work is needed, I quote it in writing at a fixed price, or we move on to a monthly plan. You're free to take the report to whoever you already work with.

## What I don't do

Windows desktops. I also don't maintain WordPress itself (plugins and themes). I can watch a WordPress site from outside like any other, or move it off WordPress. I'm happy to tell you who to ask for the rest.

## About me

I've worked as an engineer for a long time, mostly on infrastructure and backend. I write up my work on this blog, with real numbers. I don't name clients unless they say it's OK, and I don't publish a problem before it's fixed.

## Contact

Email [me@troshenkov.dev](mailto:me@troshenkov.dev?subject=Check%20request) or message me on [LinkedIn](https://linkedin.com/in/troshenkov-d). I answer within one working day.
