---
title: "Before the ads go live: hardening a small-business lead site on Cloudflare Free"
date: 2026-12-05
draft: false
description: "A remodeling company was about to pay for every click. What I checked and fixed on the lead form before launch — with the test results, and $0 in new tooling."
---

A Bay Area remodeling company was about to start Google and Meta ads. Every click would land on one page with one quote form. The form is the business: if it breaks, gets flooded, or loses the ad tags on the way in, the ad budget keeps burning and nobody notices.

The site is a Next.js app on a small server, published through a Cloudflare Tunnel — no open ports on the box. Everything below runs on Cloudflare's free plan plus free tiers of monitoring. Here is what I checked before launch, and what each check actually showed.

## 1. Make the form expensive to abuse

A public form with a paid ad behind it attracts bots. Four layers, cheapest first:

- **Honeypot field** — a hidden input real people never fill.
- **Cloudflare Turnstile** — a captcha that is invisible to most visitors.
- **App-level limit** — 5 submissions per minute per visitor IP, keyed on the real client IP Cloudflare passes along, not the tunnel's.
- **Edge rate limit** (Cloudflare WAF) — any `POST` to `/api/*`: more than 10 requests in 10 seconds from one IP is blocked for 10 seconds. Bots stop before they reach the server.

The free plan fixes the window and block time at 10 seconds, which is enough here.

**Test, not trust.** The rule I first created in the dashboard was not actually in the zone. I recreated it through the API and fired 30 `POST`s in a row:

| Requests | Result |
|---|---|
| 1–12 | `204` — passed to the app |
| 13–30 | `429` — blocked at Cloudflare (`error code: 1015`) |
| after 10 s | `204` again |

Normal page views (`GET`) were not affected.

## 2. Don't lose the click on the way in

Ads append tracking parameters (`?utm_source=…`, `gclid`, `fbclid`). If a redirect drops them, the visit can no longer be tied back to the ad that paid for it. Two things were wrong:

- `http://` served the page and the form **unencrypted**. Turned on *Always Use HTTPS*.
- `www.` had no redirect rule. Added a single 301 rule to the bare domain.

Checked that both keep the path and the query string:

```text
http://…/?utm_source=t            → 301 https://…/?utm_source=t
www…/privacy?utm_source=fb        → 301 https://<domain>/privacy?utm_source=fb
```

## 3. Make sure the email lands — and nobody else can send it

Each lead triggers an email to the team and an auto-reply to the customer. The sending domain has SPF, DKIM and DMARC. DMARC started at `p=none`, which only observes — but it had **no report address**, so there was nothing to observe. I added `rua=` reporting; after a week of clean reports it will move to `p=quarantine`.

I also turned on DNSSEC for the domain.

## 4. Monitor the thing that makes money

"Homepage is up" says little. The form can fail while the page loads fine: an expired API key, a revoked captcha secret, a CRM that's down.

So the app has a health endpoint for the **lead path itself**. It checks every dependency a submission needs — the CRM ingest key, the email provider, the captcha secret, and a local spool directory — and returns one word a monitor can look for. An external monitor polls it every 3 minutes, alongside a plain uptime check and a heartbeat from the server.

Behind it, a lead is never silently dropped:

1. Normal path: the lead goes into the CRM.
2. CRM fails → the lead goes to the team by email.
3. Both fail → the lead is written to a file on disk, the visitor gets an error, and the heartbeat goes red until the file is cleared.

## 5. Lock down the browser side

A strict Content Security Policy is **enforced**, not just report-only: the page may load scripts only from an allowlist (analytics, ad pixels, captcha). I checked the allowlist in a real browser with every tag firing before switching it on. Violations are reported to an endpoint on the site, so a broken tag shows up in the logs instead of being guessed at.

## 6. Speed check

Lighthouse, mobile, production, three runs:

| Performance | Accessibility | Best Practices | LCP (simulated slow 4G) |
|---|---|---|---|
| 90 / 94 / 94 | 100 | 100 | 2.8 s |

The largest element is the hero photo. Real server response is about 175 ms.

## What it cost

No new paid tools: Cloudflare Free, a free monitoring tier, and an existing small server. The constraints of the free tiers — a fixed 10-second rate-limit window, email-only alerts — were acceptable for a single-form site.

## The checklist

- [ ] Honeypot + captcha + app-level rate limit on the form
- [ ] Edge rate limit on `POST /api/*` — **and a burst test proving it blocks**
- [ ] HTTP → HTTPS and `www` → apex, both keeping path and query string
- [ ] SPF, DKIM, DMARC with a report address; tighten DMARC after clean reports
- [ ] DNSSEC on
- [ ] Health check for the lead path, not just the homepage
- [ ] A fallback when the CRM is down, and one more when email is down too
- [ ] Enforced CSP, verified in a browser with all tags firing
- [ ] Lighthouse on mobile, on production

The common thread: every setting was confirmed from the outside after it was made. One of them — the rate limit — looked saved and wasn't.
