---
title: "Services"
og_title: "Server, email and website support for small businesses"
og_text: "Start with a free outside check of your website, domain and email."
seo_title: "Server, email and website support for small businesses"
description: "I run servers, email, domains and websites for small companies with no IT person. Monthly plans from $150, a $480 tech check, and a free outside check."
# The three cards on the home page. Keep the prices the same as in the table below.
plans:
  - name: "Watch"
    anchor: "watch"
    lead: "Someone notices before your customers do."
    text: "I monitor your site, server, lead form, domain and email records, and tell you when something goes wrong."
    price: "$150 a month per system"
  - name: "Care"
    anchor: "care"
    lead: "Someone notices, and fixes it."
    text: "Everything in Watch, plus security updates, a monthly test that your backup can be restored, and repairs."
    price: "From $800 a month, 4 hours included"
  - name: "Ops"
    anchor: "ops"
    lead: "A part-time engineer who knows your setup."
    text: "Everything in Care, plus time for bigger work, like changing providers or preparing for a security review."
    price: "From $2,000 a month, 16 hours included"
---

I run the servers, email, domains and websites of small companies that don't have an IT person. Many of the problems I look for are ones a remodeling company would notice too late: a quote form that stopped sending, estimates that land in spam, a backup nobody has tried to open.

You pay monthly. I watch it, I tell you when something breaks, and once a month you get a short report. Remote anywhere, or on-site in the Bay Area.

Not sure what you need? [Ask for a free outside check](mailto:me@troshenkov.dev?subject=Free%20outside%20check). I need no access, and you get a one-page list.

| Plan | For | Cost |
|---|---|---|
| [Watch](#watch) | you want someone to notice before your customers do | $150 a month per system |
| [Care](#care) | you want someone to notice and to fix it | from $800 a month, 4 hours included |
| [Ops](#ops) | you want a part-time engineer who knows your setup | from $2,000 a month, 16 hours included |

Month to month, no long contract. I also do two kinds of one-time projects: [connecting your tools](#connecting-your-tools) and [moving a site off a CMS](#moving-a-site-off-a-cms).

## Watch

Things break at night or on a weekend, and usually the customer finds out first. With Watch, the alerts come to me.

A system is one server, or one site with its domain and email records.

- Monitoring of the site, the server and the lead form itself, not only the homepage
- A regular signal from the server, so I notice when it goes silent
- Domain and certificate expiry dates, so nothing runs out by surprise
- The settings that keep your email out of spam and stop others from using your name (SPF, DKIM, DMARC), with the reports read by a person
- A short monthly report with what happened

When something goes wrong I tell you what it is and what it would take to fix. Fixes are not included in Watch. I quote them, or do them at $120 an hour if you say go.

## Care

Everything in Watch, and I fix what breaks.

- Security updates every month, and disk cleanup that runs on its own
- A restore test from the backup every month, not only "the backup ran"
- Safer changes: if a new version of the site fails its check, the old one comes back on its own
- Who can log in (SSH keys, VPN accounts, admin panels), and removing people who left
- 4 hours of work a month included. Extra hours are $120, and I ask you first

Care starts after a [tech check](#tech-check), so I know the system before I'm responsible for it.

## Ops

Everything in Care, with 16 hours a month for bigger work, such as a move between providers, the cloud bill, a new test copy of your system, the way new versions go live, or getting ready for a security review.

You get one person who knows your setup. Extra hours are $120, and I ask you first. Like Care, it starts after a tech check.

## A system I run

renovation.contact is the lead site of a family member's remodeling company in the Bay Area. I built it and I run it, with the CRM, the email, the monitoring and the server behind it.

- If the CRM is down, a new lead goes to the team's inbox. If email is down too, it is saved on the server.
- One check covers the whole path of a lead, not only the homepage. When it fails, the alert comes to me.
- If a new version fails its health check, the old one comes back on its own.

The details are in [what happens to a lead when the CRM is down](/posts/lead-never-lost/).

## Tech check

What I look for is the thing nobody thought to ask about: an old domain that lets anyone send email as you, an old website address that shows an error page, a backup nobody has ever restored. The tech check finds these before they cost you a client.

The tech check is a small audit of your website, email, domains and backups, in plain English. It has two steps.

### Free outside check

I look only at what anyone on the internet can see, so I need no access and change nothing. It takes me about 15 minutes.

- Whether someone can send email as your company, and whether your own emails pass
- When your domains and certificates expire
- Old domains and addresses that still point somewhere, like a website that is gone
- Whether your website redirects to https and keeps the ad tags, so you can see which ad brought a visitor
- Whether your contact form delivers, with one test request agreed with you first

You get a one-page list, most important first. Each line says what I found, what it can cost you, and what it takes to fix. I can take a few of these a week, for companies that write to me.

### Full tech check, $480 {#full-tech-check}

About 4 hours, with read-only access. Everything in the outside check, and:

- Who can log in where (email admin, domain registrar, website host, Google Business Profile, ad accounts), and people who left but still can
- Where your photos, plans, contracts and estimates live, whether there is a backup, and whether a file can actually be restored from it
- Your lead form, followed from the ad click to your inbox and CRM: spam protection, the notice to your team, the auto-reply, and what happens to a lead when the CRM or the email service is down
- Whether each lead shows which ad brought it
- Tools someone built themselves, like a script, a spreadsheet macro or an AI-built form, and what breaks if that person is gone
- If you run your own server: disk space, backups, pending updates, open ports, monitoring, and for Docker, which containers can reach which

Small things I fix on the spot, with your OK and access for that one change. Everything else is in the report, each with a fixed price to fix. If your setup is bigger than 4 hours can cover, I tell you before I start. If you start Care or Ops within 30 days, I take the $480 off the first month.

Examples of what a check finds: [a lead form before the ads went live](/posts/before-the-ads-go-live/), and [containers that could reach a database they shouldn't](/posts/container-network-isolation/).

### What you get

The full check ends with a short report in plain English. What I checked, what I found with the evidence (command output, test results, screenshots), what I fixed, and what is still a risk, most important first. If more work is needed, I quote it in writing at a fixed price, or we move on to a monthly plan. You're free to take the report to whoever you already work with.

## How it works

1. You write a few lines about what you run and what worries you, and your domain names.
2. I do the free outside check and send you the list, by email or on a short call if you prefer. Nothing is paid at this step. I tell you which plan fits, or whether you need anything at all. If it isn't something I'd do well, I say so.
3. You give me access. For Watch and for the tech check, read-only access is usually enough. I don't change anything without telling you first.
4. For Watch, I set up the monitoring and send you the first report. For the tech check, I do the check, fix what we agreed on, and send the report.

## Connecting your tools

If someone in your office copies leads from email into the CRM by hand, the tools can do it for them. I connect the services you already use, such as your website form, CRM, email and ad tracking.

- I check first whether your tools can be connected, and tell you if they can't
- If one service is down, the data is kept or you get an alert, so nothing disappears quietly
- You get a short description of what is connected to what

I quote it in writing at a fixed price, after I've seen what you use. After that, Watch or Care can keep an eye on it.

## Moving a site off a CMS

If your site runs on WordPress or another CMS, and the updates, plugins and break-ins have become a job of their own, I can move it to Node.js or another platform that needs less looking after.

### When it makes sense

- Your site changes a few times a year, but its plugins need updates all the time.
- An update has broken the site, or someone has broken into it.
- You pay for plugins or repairs you wouldn't need on a simpler site.

### When I'd leave it where it is

- You or your team edit the site every week and like the editor.
- You run a shop or bookings on it, and they work.
- The site is up to date and gives you no trouble.

A new site still needs some updates, just fewer parts that can break.

### What the move includes

- The same pages and the same addresses, with redirects for anything that moves, so search results keep working
- Forms, analytics and ad tags carried over and tested
- A way for you to edit text without a developer, if you need one
- The old site kept until the new one has run for a while

From $3,000 for a site of up to 15 pages. Larger sites are quoted in writing after I've looked at them. After the move the site can go on Watch or Care like anything else.

## What I don't do

Windows desktops. I also don't maintain WordPress itself (plugins and themes). I can watch a WordPress site from outside like any other, or move it off WordPress. I'm happy to tell you who to ask for the rest.

## Contact

Email [me@troshenkov.dev](mailto:me@troshenkov.dev?subject=Tech%20check) or message me on [LinkedIn](https://linkedin.com/in/troshenkov-d). I answer within one working day.
