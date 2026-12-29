---
title: "dig +short prints a timeout to stdout, and your script reads it as an answer"
date: 2026-12-08
draft: true
description: "When a DNS query times out, dig +short writes the error to stdout with exit code 9. Scripts that read its output take the error text as a record."
topic: "Domains"
why: "A check of your domain can report a problem that isn't there."
---

A DNS audit script I was fixing reported this for my domain:

```text
[FAIL] support.troshenkov.dev -> CNAME ;; connection timed out; no servers could be reached does not resolve (DANGLING, takeover risk)
```

I don't have a `support` subdomain. The script asked for its CNAME with `dig +short`, the query timed out, and `dig` printed the error where the answer would be:

```text
$ dig +short @192.0.2.1 example.com +time=1 +tries=1 2>/dev/null
;; connection timed out; no servers could be reached
$ echo $?
9
```

The error goes to stdout, not stderr, so `2>/dev/null` doesn't hide it, and `$(dig +short ...)` captures it as if it were a record. Checked with DiG 9.16.

Two fixes, and I'd use both. Check the exit code (9 means no reply from any server). And drop lines that start with `;;`, which a real answer never does:

```bash
answer=$(dig +short "$name" CNAME) || answer=""       # exit 9 = no reply
answer=$(printf '%s\n' "$answer" | grep -v '^;;')
```

A timeout then looks like "no answer". If that matters, ask again before calling the record missing. In the same script, one dropped query had also turned into "this domain has no DMARC record". Five more queries all got the record.
