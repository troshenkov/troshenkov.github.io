---
title: "Dependabot merged 75 updates. None of them reached production."
seo_title: "Dependabot auto-merge doesn't trigger the deploy workflow"
date: 2027-01-05
draft: true
description: "Dependabot auto-merge with GITHUB_TOKEN does not trigger the deploy workflow. 75 updates were merged and production still ran code from June."
topic: "Updates"
why: "Security updates can look finished while your customers still use the old version."
---

For five months a CRM I'm building for contractors looked well maintained. Production was running code from June the whole time.

Dependabot opened pull requests for dependency updates, and an auto-merge workflow merged the minor and patch ones when tests passed. Every merge was green. Nothing failed, so nothing told me.

I noticed it myself on November 30, looking at the project on GitHub's website. The last deploy was from June 21. Since then Dependabot had merged 75 updates, and none of them were live. About half were development or build tools that don't run on the server anyway. The other 39 were not.

Some of them mattered. In December I ran `npm audit` on both versions of the code. Four packages with high-severity advisories in the June version were already updated or gone on main by November 30. I didn't check whether anyone could have used those holes in this app. But the fixes were merged, and the server didn't have them.

So why did 75 merges stop there?

## Merged, but never deployed

The merges themselves worked. Every update landed on main. The deploy job lives in the CI workflow that runs on pushes to main, and that workflow never started.

GitHub has an auto-merge setting, but it's off in this project. A small workflow I added in March does the merging, and it uses the built-in `GITHUB_TOKEN`. GitHub doesn't start other workflows from pushes made with that token, to avoid loops. The [documentation](https://docs.github.com/en/actions/concepts/security/github_token) says so: events triggered by the `GITHUB_TOKEN` "will not create a new workflow run", with a few exceptions. So each auto-merge was a push that nothing listened to. No run, so no failed run, so no alert.

When I merge something myself, the deploy does start. That would have carried all the waiting updates with it. But I didn't merge anything into this project from June 21 to November 30. The robot was the only one working on it, and its work was the only kind that never shipped.

## A daily nudge

The fix is a small scheduled workflow, once a day. It compares the head of main with the commit of the last successful CI run on main. If app files changed since then, it starts CI on main with `workflow_dispatch`, which `GITHUB_TOKEN` is allowed to trigger. If a run is already going, or only docs changed, it does nothing. A failed run gets retried the next day.

Merging that fix was my own push, so it started the deploy and took all 75 updates with it.

The daily check had its real test two weeks later. On December 13 the auto-merge took a group of updates for the backend's development tools. Less than two hours later the check saw that main was ahead, started CI, and the new version was live. I did nothing.

## Check yours

- Compare the image or build date in production with the last merge on main. If production is older, find out why.
- Search your workflows for merges or pushes made with `GITHUB_TOKEN` that you expect to start a deploy.
- For each auto-merged dependency, is there a step that proves it's deployed (a version or commit SHA in a health endpoint)?

If nobody on your side looks after this, it's part of the [tech check](/services/#tech-check). I'm also on [LinkedIn](https://linkedin.com/in/troshenkov-d).
