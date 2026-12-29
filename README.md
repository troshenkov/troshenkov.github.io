# blog

Personal blog of Dmitry Troshenkov. Hugo, no theme, no JavaScript.

Needs Hugo 0.171.2 or newer (`site.Language.Locale` and the `locale` config key don't exist before 0.158). CI pins the version in `pages.yml` (`HUGO_VERSION`).

```bash
hugo server -D   # preview with drafts at http://localhost:1313/
hugo --minify    # build to public/
```

Every post has two front matter fields for its card on the home page and in `/posts/`:

- `topic`: one short label, such as "Lead forms"
- `why`: one plain sentence for a business owner, why the post matters to them. Without it the card shows `description`.

The link preview image of each page is drawn by `layouts/partials/og-image.html`: title, `topic`, `why` and the portrait. On other pages `og_title` and `og_text` in the front matter set the two texts.

The three service cards on the home page come from `plans` in `content/services.md`.

Deployed to GitHub Pages by `.github/workflows/pages.yml` on push to `main`. Pull requests run the same build (warnings fail it) without deploying.
