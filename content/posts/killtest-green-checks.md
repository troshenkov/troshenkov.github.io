---
title: "All 28 checks passed, and the fix cut off the VPN it was protecting"
seo_title: "nmcli device modify removed my WireGuard host route"
date: 2026-12-17
draft: false
lastmod: 2026-12-29
description: "nmcli device modify made NetworkManager re-apply the connection and remove the host route to my WireGuard VPN server. All unit checks stayed green."
topic: "VPN"
why: "A safety tool can pass every automatic check and still fail on a real connection."
---

All 28 automated checks were green, on 7 Linux distributions. Then I ran the first test on a real connection. It failed at step 1, and what broke it was a fix I had just merged. My VPN was connected and nothing could pass through it.

The script is a wrapper around a VPN client on Linux. The client brings up a WireGuard tunnel. The script adds what the client doesn't have, mainly a kill switch, a set of firewall rules that block all traffic outside the tunnel, so that my real address doesn't show if the VPN drops. It also points DNS through the tunnel with `nmcli device modify`.

I had just merged a new version after a review with an AI assistant. It fixed several things and added 28 unit checks. They ran in CI on RHEL, Rocky, Alma, Fedora, Debian and two Ubuntu releases. All green.

## Why the checks could not see it

The checks load the script and test its logic. They parse a server list, build the firewall rules, compare them with what should be there. They run in containers. A container has no firewalld, no NetworkManager and no tunnel.

So none of them could answer the one question the script exists for. If the tunnel drops, is the traffic really blocked?

The changelog of that version said it in plain words. The firewall and tunnel changes had not run on a real connection yet. I merged it anyway, on the green checks.

For that question the script has its own test, `killtest`. It has five steps and needs a real machine with a real VPN.

```bash
step "1. up (turns the IPv4 kill switch on)"
cmd_up || die "up failed; test stopped."
step "2. check (sudo session open, so the rules are read)"
cmd_check || rc=1
step "3. drop the tunnel on purpose, then try the Internet"
sudo ip link set "$TUN_IFACE" down
# By address (no DNS needed) and by name (needs a DNS lookup first).
if curl -4 -sS -m 5 -o /dev/null https://1.1.1.1/cdn-cgi/trace; then
    echo "LEAK: a request by address went out without the tunnel"; rc=1
...
```

(Shortened. Steps 4 and 5 switch everything off, check that the normal connection is back, and connect again.)

## What happened

I was already connected when I started the test. It never got to step 3. Step 1, a plain `up` on a tunnel that was already up, ended with

```text
No Internet through the tunnel
```

The tunnel was there. The client said it was connected. Nothing went through. I ran `down` and the normal connection came back.

The answer was in the NetworkManager log, in the same second.

```text
Dec 10 16:58:20 desktop NetworkManager[1052]: <info>  audit: op="device-reapply" interface="wlan0" ifindex=3 pid=68028 uid=1000 result="success"
Dec 10 16:58:20 desktop NetworkManager[1052]: <info>  audit: op="device-reapply" interface="wlan0" ifindex=3 args="ipv6.ignore-auto-dns" pid=68038 uid=1000 result="success"
```

(Host, interface and server names are changed here and below, addresses are replaced with placeholders.)

`nmcli device modify` does not only change the DNS servers. NetworkManager re-applies the whole connection on that network card. A re-apply removes routes that NetworkManager did not add itself.

One route on that card was not NetworkManager's. A full-tunnel WireGuard setup sends everything into the tunnel, and "everything" includes the VPN server's own address. So when the tunnel comes up, a PostUp line adds one exception, a route to the server through the normal gateway.

```text
ip route replace <vpn-server-ip>/32 via <gateway> dev wlan0
```

Without that exception the encrypted packets of the tunnel are routed into the tunnel. They never leave the machine. The interface is up, the client is happy, and every request times out.

{{< diagram "tunnel-route-loop" "The route to the VPN server keeps the tunnel's own packets out of the tunnel. Without it they go back in and never leave the machine." >}}

The old version changed DNS once, before connecting, when that route did not exist yet. The new version was more careful. It set DNS again on every `up`, also on a tunnel that was already connected. That one extra call removed the route.

I did not reproduce it on purpose afterwards. The cause is read from those two log lines and from what a re-apply does.

## What I changed

On a tunnel that is already up, the script now leaves DNS alone unless a resolver is outside the tunnel. If it has to change DNS, it checks the route to the VPN server afterwards and puts it back with `ip route replace`.

The check itself is one question to the kernel. Which way would a packet to the VPN server go?

```bash
[[ "$(ip route get "$ip" 2>/dev/null | head -1)" != *"dev $TUN_IFACE"* ]]
```

If the answer names the tunnel interface, the route is gone. `check` and `status` now report that too, without sudo.

Three unit checks were added for this, with a fake `ip` command. They test that the script reads the answer right. They still can't tell whether NetworkManager removes a route.

## Proof

13 minutes after the failure I ran the same test on the fixed version. Step 1, on the connected tunnel, now left DNS alone.

```text
##### 17:11:44 1. up (turns the IPv4 kill switch on)
[=] VPN already connected to <server>.
[=] DNS already goes through the tunnel.
[+] IPv4 kill switch on (eth0 wlan0): only <vpn-server-ip>:51820 and the LAN outside the tunnel.
```

Then the step the whole thing is for. The tunnel goes down on purpose and the test tries the Internet twice, once by address and once by name.

```text
##### 17:12:04 3. drop the tunnel on purpose, then try the Internet
curl: (7) Failed to connect to 1.1.1.1 port 443: Connection refused
BLOCKED: by address (expected)
curl: (6) Could not resolve host: icanhazip.com
BLOCKED: by name (expected)
```

`down` removed the rules and the normal connection came back. `up` connected again.

```text
[-] IPv4 kill switch off (20 rules removed).
...
Internet OK after down
...
=== KILLTEST PASSED ===
```

That was the first time the IPv4 kill switch was seen holding with the tunnel really down. Before that run it was only rules that looked right.

## Check yours

This applies if you run WireGuard and NetworkManager on the same machine, with a tunnel that takes all traffic.

- Find the VPN server's address: `sudo wg show wg0 endpoints`
- Ask which way a packet to it goes: `ip route get <that address>`. It should name your normal network card and gateway. If it says `dev wg0`, the tunnel is sending its own packets into itself.
- Any `nmcli device modify` or `nmcli device reapply` on the card under the tunnel can remove that route. Run the two commands above after it.
- If your setup has a kill switch, test it with the tunnel really down, by address and by name. Rules that look right are not a test.

Another time everything looked green, [a deploy script had skipped its own health check](/posts/docker-compose-exec-stdin-ssh-script/).

The script, the test and the changelog are public at [github.com/troshenkov/vyprvpn](https://github.com/troshenkov/vyprvpn). Or message me on [LinkedIn](https://linkedin.com/in/troshenkov-d).
