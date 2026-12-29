---
title: "The SSH key my CI uses to deploy could do anything on the server. Now it can only deploy merged code"
seo_title: "Limit an SSH deploy key with a forced command"
date: 2027-01-12
draft: true
description: "A stolen CI deploy key was as good as root on my Docker host. An SSH forced command in authorized_keys now limits it to commits merged to main."
topic: "Security"
why: "One leaked password or key shouldn't give a stranger your whole server."
---

If someone had copied the SSH key my GitHub Actions uses to deploy a website, they would have had the whole server. The key opened a shell as a user that runs Docker, and on a normal Docker install that is as good as root.

The key sits in GitHub secrets, and one leaked secret would have been enough. It only had one job, though. Could I make a deploy key that can deploy and do nothing else?

## Why the key was that strong

The workflow sent a whole bash script over SSH and ran it:

```yaml
ssh server "bash -s -- /srv/website $SHA" < scripts/deploy/remote-deploy.sh
```

That is convenient, because the script lives in the repo and changes with it. But it means the server runs whatever it is sent. Whoever has the key can send something else.

## One key, one program

OpenSSH can tie a key to one command. In `authorized_keys` on the server, the key's line gets a prefix:

```text
restrict,command="/usr/local/libexec/website-deploy" ssh-ed25519 AAAA... github-deploy
```

Whatever the client asks for, the server runs that one program and puts the request in a variable, `SSH_ORIGINAL_COMMAND`. `restrict` turns off port forwarding, agent forwarding, X11 and the terminal.

The program is a short bash script I call the gate. Root owns it, so the deploy user can't edit it. It accepts `deploy` with a full commit SHA, and `set-env`, which can change two allowed settings of the app. Everything else is refused and logged.

So the shell was gone. But a key that can deploy any commit can still run any code, if the commit brings its own deploy script.

## "The commit exists" is not enough

The gate could check that the commit exists in my repository. But GitHub also hands out commits that nobody merged. I tried it with an open pull request, and `git fetch` with its SHA worked in an empty repository.

So the commit has to be on `main`. This is the core of the gate, shortened:

```bash
set -f
read -r -a args <<< "$SSH_ORIGINAL_COMMAND"
set +f

case "${args[0]:-}" in
  deploy)
    [ "${#args[@]}" -eq 2 ] || reject "usage: deploy <40-character sha>"
    sha="${args[1]}"
    [[ "$sha" =~ ^[0-9a-f]{40}$ ]] || reject "commit must be a full 40-character lowercase SHA"
    git fetch --quiet origin main
    git cat-file -e "${sha}^{commit}" 2>/dev/null || git fetch --quiet origin "$sha" 2>/dev/null \
      || reject "commit ${sha} not found on origin"
    git merge-base --is-ancestor "$sha" origin/main || reject "commit ${sha} is not on origin/main"
    script="$(git show "${sha}:scripts/deploy/remote-deploy.sh")"
    exec bash -c "$script" remote-deploy "$DIR" "$sha" < /dev/null
    ;;
  ...
esac
```

The request is only split into words, there is no `eval`. The deploy script comes from the merged commit, not from whoever is connecting.

## A green deploy that proved nothing

I installed the gate and deployed through it. Then I restricted the key, deployed again, and that was green too. My notes from that evening say it worked with the restricted key.

It didn't. The workflow calls the gate by its full path, so the deploy looks the same with a restricted key and with an open one. But the same log had the answer. Before each deploy, the workflow checks that the server is there with a plain `echo` over SSH, and the server had answered it. A restricted key can't run `echo`. So at that moment the key was still a full login. I read that log properly only weeks later, while checking facts for this post.

Two days after that deploy, the next one failed before it touched the site:

```text
deploy gate: unknown command 'echo' (allowed: set-env, deploy <sha>)
```

By then the restriction was working, and it had locked out my own workflow. I can't tell from the logs when it started. I added a third command, `ping`, that only says the gate is there, and the workflow uses that now.

But an accident is not a test, and a green deploy had already fooled me once.

## The test

So I made a throwaway key on the real server, gave it the same prefix as the real one, and asked for things a thief would ask for:

```text
$ ssh server ping
gate ok: server
$ ssh server id
::error::deploy gate: unknown command 'id' (allowed: ping, set-env, deploy <sha>)
$ ssh server docker ps
::error::deploy gate: unknown command 'docker' (allowed: ping, set-env, deploy <sha>)
$ ssh server cat .env
::error::deploy gate: unknown command 'cat' (allowed: ping, set-env, deploy <sha>)
```

A login without a command, a terminal, file transfer and port forwarding were refused too. The last question was the one that matters most, a real commit from a pull request I haven't merged:

```text
$ ssh server deploy f5045ba171c725d4b333f6f7bd6c8c947ed3a47a
::error::deploy gate: commit f5045ba171c725d4b333f6f7bd6c8c947ed3a47a is not on origin/main
```

Then I removed the throwaway key and checked that it no longer works. Names in the commands and output are changed.

## What it doesn't fix

Someone who can push to `main` can still deploy anything, and that includes someone who takes over my GitHub account. A stolen key can still redeploy an older commit from `main` or change those two settings. But it can't open a shell, and it can't run code that was never merged.

## Check yours

On the server, look at the line of your CI key in the deploy user's `~/.ssh/authorized_keys`:

```bash
grep -v '^#' ~/.ssh/authorized_keys | cut -c1-60
```

If the line starts with `ssh-ed25519` or `ssh-rsa` and has no `command=`, the key is a full login. If you add one, look for every `ssh` call in your workflow first. I missed one. Then ask for something the key must not do, and check that it's refused.

If you want me to look at how your deploys reach your server, message me on [LinkedIn](https://linkedin.com/in/troshenkov-d).
