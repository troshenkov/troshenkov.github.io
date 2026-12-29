---
title: "A website container that could reach the CRM database"
seo_title: "How to isolate Docker Compose projects on one server"
date: 2026-12-05
draft: false
lastmod: 2026-12-29
description: "Two Docker Compose stacks on one server. How I cut a public website off from the CRM database and Redis, and tested it from inside."
topic: "Security"
why: "If someone breaks into your website, your customer data shouldn't be one step away."
---

I run two things on one small server: the website of a family member's remodeling company, and a CRM I'm building for contractors. Each is its own Docker Compose project. The website has one job that touches the CRM. When someone fills in the quote form, it sends the lead to the CRM API.

To make that call work, the website container was added to the CRM's Docker network. It worked. It also meant that from inside the website container I could open a connection to:

| Service | Port |
|---|---|
| CRM database (Postgres) | 5432 |
| Redis, no password | 6379 |
| CRM frontend | 80 |
| CRM marketing site | 80 |
| Tunnel (cloudflared) metrics | 20241 |

<!--more-->

{{< diagram "container-networks-before" "Before the change the website sat on the CRM network and could open every port on it." >}}

The website is the most exposed part of the setup. It is public, it takes form input from anyone, and it loads third-party scripts for ads and analytics. If someone ever found a way to run code in it, the CRM database would be one hop away.

## Why it happens

Joining another project's network is the usual way to let two Compose stacks talk. A Docker network has no rules inside it. Every container on it can reach every port of every other container on it. So a website that needs one API call can also reach everything else the CRM runs.

## What I did

I added a second network on the CRM side with only one member, the backend:

```yaml
# CRM docker-compose.yml
services:
  gcframe-backend:
    networks:
      - gcframe-net       # the CRM network, with the database, Redis and frontend
      - gcframe-ingest    # the only network outside stacks may join

networks:
  gcframe-ingest:
    name: gcframe-ingest  # fixed name, so it doesn't depend on the compose project name
```

The website leaves the CRM's main network and joins only that one, next to its own:

```yaml
# website docker-compose.yml
services:
  website:
    networks:
      - website-net       # its own network, shared with its tunnel
      - gcframe-ingest    # the CRM backend and nothing else

networks:
  website-net:
  gcframe-ingest:
    external: true
```

The ingest URL in the website config (`http://gcframe-backend:4000`) did not change, because the backend has the same name on both networks.

{{< diagram "container-networks-after" "After the change the backend is the only CRM container that shares a network with the website." >}}

## The order of the rollout matters

The website now expects a network that the CRM creates. If the website is deployed first, its container can't start because the network doesn't exist yet. So the order was:

1. Deploy the CRM change. It creates the new network and recreates the backend container (a short restart).
2. Then deploy the website change.

The website deploy script rolls back automatically when the new container fails its health check, so the wrong order would have cost a failed deploy, not downtime. Still better to do it in the right order.

## Proof

I ran this from inside the website container. It looks up each name, then tries a TCP connection by name and by the old IP address on the CRM network:

```js
// docker exec -i website node - < check.js
const net = require('net'), dns = require('dns').promises;
const targets = [
  ['gcframe-backend', '172.20.0.2', 4000],
  ['gcframe-postgres', '172.19.0.2', 5432],
  ['gcframe-redis', '172.19.0.3', 6379],
  ['gcframe-frontend', '172.19.0.6', 80],
  ['gcframe-www', '172.19.0.7', 80],
  ['gcframe-cloudflared', '172.19.0.4', 20241],
];
const tcp = (host, port) => new Promise(r => {
  const s = net.connect({ host, port, timeout: 3000 });
  s.on('connect', () => { s.destroy(); r('open'); });
  s.on('timeout', () => { s.destroy(); r('timeout'); });
  s.on('error', e => r(e.code));
});
(async () => {
  for (const [name, ip, port] of targets) {
    let addr;
    try { addr = (await dns.lookup(name)).address; } catch (e) { addr = e.code; }
    const byName = addr.includes('.') ? await tcp(name, port) : '-';
    console.log(`${name}:${port}`, `dns=${addr}`, `by-name=${byName}`, `by-ip(${ip})=${await tcp(ip, port)}`);
  }
})();
```

Output:

```text
gcframe-backend:4000 dns=172.20.0.2 by-name=open by-ip(172.20.0.2)=open
gcframe-postgres:5432 dns=ENOTFOUND by-name=- by-ip(172.19.0.2)=timeout
gcframe-redis:6379 dns=ENOTFOUND by-name=- by-ip(172.19.0.3)=timeout
gcframe-frontend:80 dns=ENOTFOUND by-name=- by-ip(172.19.0.6)=timeout
gcframe-www:80 dns=ENOTFOUND by-name=- by-ip(172.19.0.7)=timeout
gcframe-cloudflared:20241 dns=ENOTFOUND by-name=- by-ip(172.19.0.4)=timeout
```

Only the backend answers. The other names don't resolve, and their addresses time out. The [lead health check](/posts/lead-never-lost/) still reports the CRM as OK.

## Redis got a password too

Only the CRM's own containers can reach Redis now, but that was no reason to leave it open. I ran into two small traps.

- The usual healthcheck `redis-cli ping` still passes when Redis answers "authentication required", because redis-cli exits with 0 on that error. The healthcheck has to look for `PONG`.
- The backend falls back to in-memory rate limiting when it can't connect to Redis. With a wrong password everything would still look green. After the deploy I checked that the rate-limit keys actually showed up in Redis.

## Check yours

If you run more than one Compose project on a server:

- See which networks a container is on: `docker inspect -f '{{json .NetworkSettings.Networks}}' <container>`
- For each public-facing container, write down which other containers it really needs, and on which port.
- From inside that container, try the database and cache ports of the other stacks (the script above works for any Node image). If something connects, the network is too wide.
- Give the shared service its own small network, and join only that.

If you want me to look at how your containers are connected, that's part of the [tech check](/services/#tech-check) on my services page. Or message me on [LinkedIn](https://linkedin.com/in/troshenkov-d).
