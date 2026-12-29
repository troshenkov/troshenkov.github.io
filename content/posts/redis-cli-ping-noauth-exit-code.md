---
title: "redis-cli ping exits 0 on NOAUTH, so your healthcheck passes"
date: 2026-12-08
draft: true
description: "redis-cli returns exit code 0 when Redis answers NOAUTH Authentication required. A Docker healthcheck has to look for PONG instead."
topic: "Servers"
why: "Monitoring can say a system is healthy while your app can't use it."
---

I added a password to Redis in a Docker Compose stack. The healthcheck was the usual one:

```yaml
healthcheck:
  test: ["CMD", "redis-cli", "ping"]
```

Before deploying, I checked what it would do once Redis had a password. `redis-cli ping` without the password doesn't get a `PONG` anymore. It gets an error, and still exits with 0:

```text
$ redis-cli ping
NOAUTH Authentication required.
$ echo $?
0
```

Checked on redis-cli 7.4.9. Docker only looks at the exit code. With that healthcheck the container would be "healthy" even if Redis refused every client, for example because the app had the wrong password.

The healthcheck now passes the password and looks for the answer itself:

```yaml
healthcheck:
  test: ["CMD-SHELL", "REDISCLI_AUTH=\"$$REDIS_PASSWORD\" redis-cli ping | grep -q PONG"]
```

`REDISCLI_AUTH` keeps the password out of the process list, where `-a` would show it. `$$` stops Compose from filling in the variable itself, so the container's own environment is used.

The same goes for any script that runs `redis-cli` and trusts the exit code. Check the output.

The longer story, about why Redis got a password in the first place, is in [A website container that could reach the CRM database](/posts/container-network-isolation/).
