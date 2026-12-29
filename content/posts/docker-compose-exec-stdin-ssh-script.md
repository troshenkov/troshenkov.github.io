---
title: "docker compose exec ate the rest of my deploy script"
seo_title: "docker compose exec stops the rest of an SSH script"
date: 2026-12-08
draft: false
lastmod: 2026-12-29
description: "docker compose exec -T read the rest of an ssh bash -s deploy script from stdin, so the last steps never ran. Redirecting stdin from /dev/null fixed it."
topic: "Updates"
why: "An update to your system can look finished while its last safety check never ran."
---

The deploy job for a CRM I'm building sends a script to the server over ssh and runs it there:

```bash
ssh server bash -s <<'REMOTE'
...
REMOTE
```

The script has six steps. I had just added the sixth, a cleanup of old images, and went to the deploy log to see what it freed. There was no step 6 in the log, and no step 5 either, the health check of the new backend. The last three deploy logs all stopped after step 4. The health check had never run in any deploy. Nothing failed, so nothing showed it. Only a smoke test after the deploy was checking the result.

Step 4 runs the database migrations inside the backend container:

```bash
docker compose exec -T backend npx prisma migrate deploy
```

`bash -s` reads the script from stdin, line by line, as it goes. `docker compose exec` also reads stdin, to pass it into the container. `-T` turns off the terminal but not stdin. So the exec took the rest of the script as its input, the migration ignored it, and when bash went to read the next line there was nothing left. It ended with exit code 0.

You can see it locally with any running Compose service:

```text
$ bash -s <<'EOF'
echo "step 1"
docker compose exec -T app sh -c 'echo "  migrate ran"'
echo "step 2"
echo "step 3"
EOF
step 1
  migrate ran
```

The fix is to give the command its own empty stdin:

```bash
docker compose exec -T backend npx prisma migrate deploy </dev/null
```

With that, the same test prints all three steps. The next deploy ran the health check ("healthy after 1 attempts") and the cleanup, which freed 1.0 GB on its first run.

The same applies to `docker run -i`, `ssh` inside the script, and anything else that reads stdin. In a script that is itself read from stdin, give each of them `</dev/null`, or copy the script to the server and run it as a file.

Another case of green checks that didn't see the problem was [a VPN fix that cut off the VPN](/posts/killtest-green-checks/).
