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

## Deploy (Cloudflare Pages)

Connect the GitHub repo in Cloudflare Pages and use:

- **Build command:**
  ```
  curl -sLO https://github.com/sass/dart-sass/releases/download/${DART_SASS_VERSION}/dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz && tar -xf dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz && export PATH=$PWD/dart-sass:$PATH && npm install && hugo --gc --minify
  ```
- **Output directory:** `public`
- **Environment variables:** `HUGO_VERSION` = your local `hugo version` number, `DART_SASS_VERSION` = a current release, e.g. `1.83.4`

Commit the `package-lock.json` that `npm install` creates, so builds use the same versions every time.

## After launch

- [ ] Add the custom domain in Cloudflare Pages.
- [ ] In Cloudflare, check that AI-crawler blocking or a managed robots.txt isn't turned on for the domain. It would override `robots.txt` here.
- [ ] Verify the site in Google Search Console and Bing Webmaster Tools, and submit `https://richardgregory.dev/sitemap.xml` to both.
- [ ] Test a page with Google's Rich Results Test to confirm the JSON-LD is picked up.
- [ ] Put the site URL in your GitHub, X, LinkedIn and Farcaster bios.
