# richardgregory.dev

Personal site of Richard Gregory. Built with Hugo and the [TeXify3](https://github.com/michaelneuper/hugo-texify3) theme.

## Local development

The theme compiles its styles with Dart Sass and PostCSS, so you need three things besides Hugo:

```bash
# 1. Theme submodule (only needed after a fresh clone)
git submodule update --init --recursive

# 2. Dart Sass
sudo snap install dart-sass        # or download a release from github.com/sass/dart-sass

# 3. PostCSS dependencies
npm install

# Run
hugo server -D                     # -D also shows drafts
```

## Writing a post

```bash
hugo new content posts/my-post-title.md
```

New posts start as drafts. Fill in `description` (it becomes your Google snippet), add specific `tags`, and set `draft = false` to publish.

## What's here for discoverability

| File | Purpose |
|---|---|
| `hugo.toml` → `[params]` | Single source of truth for name, role, description, topics and profile links |
| `layouts/partials/seo/jsonld.html` | schema.org JSON-LD: `Person`, `WebSite`, `ProfilePage` (home and CV), `BlogPosting` (posts) |
| `layouts/_default/baseof.html` | Overrides the theme's `<head>`: better titles and descriptions, JSON-LD, `rel="me"` profile links |
| `layouts/robots.txt` | Allows all crawlers, including AI search crawlers, and points to the sitemap |
| `layouts/index.llms.txt` | Generates `/llms.txt`, a plain-text summary of the site and every post for AI tools |
| `content/cv.md` | Plain-HTML CV at `/cv/` |

## Deploy (GitHub Pages)

`.github/workflows/deploy.yml` builds the site on every pull request and deploys it on every push to `main`. The tool versions are pinned at the top of that file.

In the repo's **Settings → Pages**, the source is **GitHub Actions** and the custom domain is `richardgregory.dev`.

## After launch

- [ ] Verify the site in Google Search Console and Bing Webmaster Tools, and submit `https://richardgregory.dev/sitemap.xml` to both.
- [ ] Test a page with Google's Rich Results Test to confirm the JSON-LD is picked up.
- [ ] Put the site URL in your GitHub, X, LinkedIn and Farcaster bios.
