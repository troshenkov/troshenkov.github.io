# CLAUDE.md

Personal blog and services site, https://troshenkov.dev/. Hugo, own layouts, one CSS file, no theme. No JavaScript except the analytics beacon in production builds.

**This repository is public.** Everything pushed is visible at once: files, branch names, commit messages, PR titles and descriptions, on any branch and with `draft: true`.

## Commands

```bash
hugo server -D                                    # preview with drafts, http://localhost:1313/
hugo --minify --panicOnWarning -d "$(mktemp -d)"  # the CI check
```

Run the second one before every commit. There are no other tests. The Hugo version is pinned as `HUGO_VERSION` in `.github/workflows/pages.yml` and is changed by hand.

## Where things are

| Path | What |
|---|---|
| `content/posts/<slug>.md` | posts |
| `content/about.md`, `content/services.md` | pages |
| `assets/diagrams/<name>.svg` | diagrams, used with `{{< diagram "name" "Caption." >}}` |
| `layouts/`, `static/css/style.css` | templates and styles |
| `hugo.toml` | site settings, home page intro, author line |

`static/BingSiteAuth.xml` proves site ownership to Bing. Do not remove it.

## Publishing

- Never commit to `main`. A push to `main` deploys the live site.
- Branch, PR, green build, owner's yes, then merge. Do not merge without that yes.
- A new post starts with `draft: true`. Change it to `false` only when the owner approves the text.
- After a deploy, open the live page and check it.

## Posts

Front matter: `title`, `date` (Pacific time, the day of publishing), `draft`, `description`. Add `lastmod` when a published post changes.

- `description` is required: it shows on the home page and in search results. Under 160 characters, no `<` or `>`.
- Do not change the file name of a published post. It is the URL.
- Every number, command and output must come from a real source. Ask when something is missing, never invent it.
- Plain, short sentences in the first person. No em or en dashes, arrows, emoji, curly quotes or bold in post text.
- The full style guide is in the owner's private notes. Use the `brand-post` skill if it is available.

## Never in this repository

- Passwords, keys and tokens, even partial or old ones.
- Client names, other people's names, personal email addresses. Allowed: renovation.contact and VS Renovation, but not its repository.
- Private IP addresses, internal host names, private file paths, links to private repositories.
- Any weakness that is not fixed yet, on any system.

If something like this was pushed, tell the owner at once. Deleting it in a new commit does not remove it from the history.
