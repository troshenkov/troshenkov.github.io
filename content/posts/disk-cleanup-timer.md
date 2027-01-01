---
title: "My server was 90% full. A simple cleanup could have deleted my way back"
seo_title: "Clean up Docker disk space without deleting the rollback image"
date: 2027-02-02
draft: true
description: "Docker images filled a small server to 90%. A cleanup timer that runs on its own, and keeps the rollback image until the disk is almost full."
topic: "Servers"
why: "A full disk can stop your website, and a careless cleanup can delete what you need to recover."
---

The server that runs a company's website and my CRM had 7.3 GB of disk left. When a disk like that fills up, Docker builds stop and deploys fail halfway. Nobody was watching it, including me.

That was November 25, and the disk was 90% full. Every deploy builds its Docker images on the server itself, and old images and build cache had piled up for months. I cleaned it by hand with two commands, `docker image prune -f` and `docker builder prune -f`. The disk went down to 23%. Nothing broke, and the old image I keep for rollback was still there.

Doing that by hand once is easy. A week later I wanted a timer that does it without me. The hard part was the question behind it. What may a script delete on this server when I'm not watching?

## What it may delete

It's one bash script for Rocky Linux, run by a timer. By default it only reports. With `--clean` it removes things that come back on their own or are safe to lose: old crash dumps and coredumps, old kernels (it keeps the newest 3), the dnf cache, rotated logs, files in /var/tmp that nobody touched for 30 days, and the journal above a size limit. In Docker it removes dangling images, unused networks, and stopped containers and build cache older than 7 days. It also empties container logs over 100 MB, even when the container is running.

It never removes Docker volumes, running containers, anything in /opt, or files in /home.

## The one image that looks like junk

My deploy script keeps the previous image of the website, tagged for rollback. No container uses it. After a month it's an unused image older than 30 days, exactly what a cleanup removes first. It's also the thing I'd need if a deploy went wrong.

So the timer runs the script with `--auto` every 6 hours, and it only acts when it has to:

- below 80%, it logs OK and exits
- 80 to 90%, it logs a warning and deletes nothing
- 90% or more, it runs the normal cleanup
- still 90% or more, it also removes Docker images that no container uses and that are older than 30 days
- still 90% or more, it logs CRITICAL and I get an email

The rollback image goes only when the other choice is a full disk.

## The first run took something I wanted

I ran it with `--clean --dry-run` first, then for real. It freed 4.3 GB. It also cut my journal.

The day before, I had made the journal persistent with a 1 GB limit, so I could read the logs after the next crash. The script trims the journal to 200 MB by default, and the first manual run did exactly that. Settings now live in /etc/disk-watch.conf, which the script reads on every run:

```
JOURNAL_MAX=1G
```

## The next day, something else was gone

The CRM's Docker build cache had disappeared. My first suspect was the new script. I read its log:

```
2026-12-03 13:21:46 Dry run finished (profile: server)
2026-12-03 13:25:07 Cleanup finished (profile: server): freed 4.3GB on /, now 27% used
2026-12-03 18:02:04 OK: usage 27%
...
2026-12-07 12:03:04 OK: usage 29%
```

After the first manual cleanup it had done nothing but say OK. The cause was the CRM's own deploy script. It pruned build cache older than 2 hours on every deploy. I changed it to 7 days, the same as the timer.

By December 31 the timer had run 115 times on a 70 GB disk. The disk had grown from 27% to 47%, and every line in the log still said OK. So it hasn't had to clean on its own yet. When it does, the rollback image will be the last thing it looks at.

## Check yours

- `df -h` and `docker system df`. How much is build cache and old images?
- `journalctl --disk-usage`. Is the journal capped, and does a cleanup job agree with that cap?
- `find /var/crash -maxdepth 1`. Old kernel crash dumps are often several GB each.
- If you have a cleanup job, does it know which image is your rollback?
- Run any cleanup with a dry run first.

If you'd rather have somebody else watch the disk, that's part of [Care](/services/#care) on my services page. Or message me on [LinkedIn](https://linkedin.com/in/troshenkov-d).
