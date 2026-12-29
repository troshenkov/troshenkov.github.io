---
title: "What happens to a lead when the CRM is down"
seo_title: "How to keep website leads when your CRM is down"
date: 2026-12-15
draft: false
lastmod: 2026-12-29
description: "A quote form that can't lose a lead quietly. CRM, then team email, then a file on disk, plus a health check and a heartbeat that alert you."
topic: "Lead forms"
why: "When one of your systems is down, a customer's request should still reach you."
---

A quote form on a small business website usually sends the lead to one place and shows "Thank you". If that somewhere is down, the visitor still sees "Thank you", the lead is gone, and nobody finds out until someone asks why the phone is quiet.

I built the lead path for the site of a family member's remodeling company so that this can't happen without an alert. The site sends leads into a CRM I'm building for contractors. Below is what happens to a lead when the CRM is down, and how the owner finds out.

## Why leads get lost

Most form handlers have one destination and treat its failure as the end. Some catch the error and still return success, because an error page looks bad. Then the uptime monitor checks the homepage, which loads fine, so everything looks green.

In my setup the CRM can go down for normal reasons. It runs on the same small server, and every deploy restarts its backend for a few seconds. A form submitted in those seconds needs somewhere else to go.

## What I did

Every lead goes through up to three places, in this order. The visitor only sees "Thank you" when the CRM or the team's inbox really has it.

1. The CRM. The request has an 8 second timeout. If it succeeds, the team email and the auto-reply to the customer are sent in the background.
2. If the CRM fails, an email to the team with the full lead. The subject starts with ACTION NEEDED and says the lead is not in the CRM. This time the code waits for the email provider to accept the message. If the CRM timed out instead of failing, the lead may already be there, so the subject says CHECK CRM and the team looks before typing it in again.
3. If email fails too, the lead is written as one JSON line to a file on a Docker volume, so it survives redeploys. The file is created with mode 600, because it holds contact details.

In the last case the visitor gets an error and can try again. That was a deliberate choice. At that point nobody on the team knows about the lead, so a "Thank you" would be a promise nobody can keep.

{{< diagram "lead-three-places" "A lead has three places to land. The visitor sees Thank you only when the CRM or the team's inbox has it." >}}

Shortened, the code looks like this:

```ts
let stored = false;
let crmUnsure = false;
try {
  await postLeadToCrm(lead);            // 8 s timeout
  stored = true;
} catch (e) {
  crmUnsure = e instanceof CrmTimeoutError;
}

if (stored) {
  inBackground("team email", sendTeamEmail);
} else {
  try {
    await sendTeamEmail();              // the only copy now, so wait for it
  } catch {
    await spoolLead(lead);              // one JSON line, file mode 600
    return Response.json({ error: "store" }, { status: 502 });
  }
}
return Response.json({ ok: true });
```

## Knowing when something is wrong

The fallback is only useful if someone finds out it was used. Two checks watch this path.

The first is a health endpoint for the lead path, `GET /api/health/lead`. It checks four things without creating anything:

| Check | How | What a failure means |
|---|---|---|
| CRM | POST `{}` with the real API key. The CRM answers 400 "phone or email required", which proves the key works. A wrong key gets 401. | leads go to email only |
| Email | a read-only call to the email provider with the real key | the fallback is broken |
| Captcha | Turnstile verify with a dummy token. "invalid-input-secret" means the secret is wrong. | the form refuses every visitor |
| Spool | the last-resort file is empty | a lead is waiting for a person |

It returns `lead-pipeline-ok` with 200, or `lead-pipeline-degraded` with 503 and the name of each failing check. It never shows a key, a URL or an error message, because it is public. The network checks are cached for 5 minutes, so frequent polling can't load the CRM or the email provider. A Better Stack keyword monitor calls it every 3 minutes and emails when the keyword is missing.

The second is a heartbeat from the server. Every 15 minutes a cron job looks at the spool file. If it is empty, it pings Better Stack. If it has a lead in it, it calls the heartbeat's fail URL, which alerts right away:

```sh
if docker compose exec -T website sh -c "test ! -s /app/data/unsent-leads.jsonl"; then
  curl -fsS -m 10 --retry 3 "$URL"
elif docker compose exec -T website sh -c "test -s /app/data/unsent-leads.jsonl"; then
  curl -fsS -m 10 --retry 3 "$URL/fail"
fi
```

If the server or the container is down, there is no ping at all, and Better Stack alerts after the hour plus 15 minutes of grace. So the same heartbeat covers "a lead is stuck" and "the server is gone".

## Proof

Unit tests cover each branch: CRM down and email accepted returns 200; both down writes the spool line and returns 502; a CRM timeout produces the "check CRM" email; email that hangs still ends in a 502 after its own timeout instead of a stuck request.

Before the change went live I ran the production build with fake CRM and email servers and clicked through it in a real browser. All 21 scenarios passed, including "CRM and email both down", which showed the error to the visitor and left one line in the spool file.

In production I ran the health checks with the real keys and with wrong ones. Each wrong key showed up as the right failing check. I also sent the heartbeat a fail ping on purpose. Better Stack opened an incident, the alert email arrived, and the next normal ping closed it 28 seconds later.

It has already caught one real problem. On December 2 the health check reported `email=unreachable` for about three minutes, a short network problem between the server and the email provider. A lead sent in those minutes would still have reached the CRM. Only its notification email was at risk, and the log shows exactly when the problem started and ended.

## What it doesn't cover

If the server itself is down, the form doesn't load, so there is nothing to save. That is the uptime monitor's job, and the heartbeat catches it too.

## Check yours

- Turn off whatever your form sends leads to (CRM, email service, Google Sheet) and submit the form. Does the visitor see "Thank you"? Where did the lead go?
- Does your monitoring check the form itself, or only that the homepage loads?
- If the form's API key expired tonight, how long until someone noticed?

The other things I checked on this form are in [what I checked before the ads went live](/posts/before-the-ads-go-live/).

If you want me to check what your form does when something is down, it's part of the [tech check](/services/#tech-check) on my services page. Or message me on [LinkedIn](https://linkedin.com/in/troshenkov-d).
