---
title: "My website needs one thing from the CRM. It could call the whole API"
seo_title: "Allow one API route between Docker networks with nginx"
date: 2027-01-26
draft: true
description: "A separate Docker network still let my website call the whole CRM API. A small nginx proxy now passes one route. The config, and the test from inside."
topic: "Security"
why: "Your website should be able to add a lead to your CRM, and do nothing else there."
---

If someone breaks into your website, what can they do in your CRM? In early December they couldn't have reached the database behind mine anymore. They could still have tried every route of its API.

The website belongs to a family member's remodeling company, and the CRM is one I'm building for contractors. Both run on one server. Earlier that month I had [cut the website off from the CRM's database](/posts/container-network-isolation/). The two shared a small Docker network with only the CRM's backend on it, and my test from inside the website showed that nothing else answered.

But the backend was the whole CRM API. The website uses one route of it, the one that adds a new lead.

<!--more-->

## Why a separate network wasn't enough

A Docker network decides which containers can talk to each other. It doesn't know what they say. Once the website could open port 4000 on the backend, it could send any request to any route.

The CRM has its own keys and logins, so this wasn't an open door. But the website is public and takes input from anyone, and a bug in any route of the API would have been in reach from there. The website needs one route, so I wanted it to see one route.

## A proxy in the backend's place

I put a small nginx container between them. It is on both networks. The backend left the shared one.

{{< diagram "ingest-proxy-one-route" "The website shares a network with the proxy only. The proxy passes one route to the CRM." >}}

This is the config, shortened:

```nginx
server {
    listen 4000;

    # Docker's DNS, asked again every 10 s, so a recreated backend is found
    resolver 127.0.0.11 valid=10s ipv6=off;

    location ~ ^/v1/public/[A-Za-z0-9_-]+/funnel/lead$ {
        limit_except POST { deny all; }

        set $backend "gcframe-api:4000";
        proxy_pass http://$backend;
        proxy_set_header Host $host;
    }

    location / {
        return 404;
    }
}
```

One route, one method. Any other path gets a 404 and any other method a 403, both from the proxy, so the request never reaches the CRM.

## The same name, twice

I didn't want to change the website. It sends leads to `http://gcframe-backend:4000`, so on the shared network the proxy answers to that name.

But the proxy is on the CRM's network too, and the real backend has the same name there. If the proxy asked Docker for `gcframe-backend`, it could get its own address back. So the backend got a second name that exists only on the CRM's network, and the proxy uses that one:

```yaml
services:
  gcframe-backend:
    networks:
      gcframe-net:
        aliases: [gcframe-api]        # only the proxy uses this name

  gcframe-ingest-proxy:
    image: nginx:alpine
    volumes:
      - ./infra/ingest-proxy/nginx.conf:/etc/nginx/conf.d/default.conf:ro
    networks:
      gcframe-net:
      gcframe-ingest:
        aliases: [gcframe-backend]    # the name the website already uses
```

The website's code and settings stayed the same.

## Proof

I tested it from the place an attacker would be, inside the website container. This script sends a few requests and then looks up two names:

```js
// docker exec -i website node - < check.js
const base = 'http://gcframe-backend:4000';
const lead = '/v1/public/acme/funnel/lead';
const tests = [
  ['POST', lead],
  ['GET', lead],
  ['GET', '/v1/leads'],
  ['POST', '/v1/leads'],
  ['GET', '/health'],
];
(async () => {
  for (const [method, path] of tests) {
    const r = await fetch(base + path, { method });
    console.log(r.status, method, path);
  }
  for (const name of ['gcframe-api', 'gcframe-postgres']) {
    await require('dns').promises.lookup(name)
      .then(a => console.log(name, a.address), e => console.log(name, e.code));
  }
})();
```

The output below is from a test copy with the same nginx config and a stand-in for the CRM:

```text
401 POST /v1/public/acme/funnel/lead
403 GET /v1/public/acme/funnel/lead
404 GET /v1/leads
404 POST /v1/leads
404 GET /health
gcframe-api ENOTFOUND
gcframe-postgres ENOTFOUND
```

The 401 is the good line. I sent no key on purpose, so it means the request went through the proxy and the CRM itself said no. The rest stopped at the proxy, and the website can't even find the backend's other name.

On the live server I had checked the same thing on December 8, right after the deploy: 401 on the lead route, 403 for the wrong method, 404 on the other paths I tried. The check that watches the whole path of a lead was green.

The proxy is one more part that can fail, and every lead goes through it. So the CRM's deploy now waits until the proxy is healthy, and if it's ever down, [the lead goes to the team's inbox](/posts/lead-never-lost/).

## Check yours

- Write down what your website needs from each system it talks to. For a CRM it is often one request.
- From inside the website container, call a route it doesn't need. If the answer comes from the application, the website can reach more than it should. A 401 counts too.
- Put a proxy in between that passes only the routes on your list, and refuses the rest by default.

If someone breaks into the website now, they can still send the CRM a fake lead. That's the one thing the website is there to do.

If you want to know what your website can reach, that's part of the [tech check](/services/#tech-check). Or message me on [LinkedIn](https://linkedin.com/in/troshenkov-d).
