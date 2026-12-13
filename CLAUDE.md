# CLAUDE.md

This is the static marketing/info website for **Kee Vault Ltd** (https://www.kee.pm/), built with [Hugo](https://gohugo.io/) and deployed on Netlify.

## Layout

| Path | Purpose |
|---|---|
| `hugo.toml` | Hugo site config: baseURL, `locale`, title, `theme = "kee"`, permalink rule for `news` (`/:year/:month/:day/:slug/`), `[security] allowContent` (required for the raw-HTML `markup: HTML` content), `titleCaseStyle = "firstupper"`, and Goldmark render-hook settings. Some of these exist only to keep output close to what Hugo 0.110 produced; see the comments in the file. |
| `netlify.toml` | Netlify build commands (`hugo`, or `hugo --baseURL $DEPLOY_PRIME_URL` for previews), `HUGO_VERSION` (pinned in `[build.environment]`), `HUGO_ENV=production` in production, and security headers including a **strict Content-Security-Policy**. |
| `themes/kee/` | The only theme, local to this repo (not a submodule). All templates live here; the root `layouts/` is empty. |
| `themes/kee/layouts/_default/baseof.html` | Base template: `<head>`, favicons, robots meta, CSS, Matomo analytics + `rid.js`, reCAPTCHA (only on pages with `recaptcha: true`), header, footer. |
| `themes/kee/layouts/partials/` | `header.html` and `footer.html`. Open Graph, schema.org and Twitter card meta tags come from Hugo's embedded partials (`opengraph.html`, `schema.html`, `twitter_cards.html`) called from `baseof.html`. |
| `themes/kee/layouts/{index,404}.html`, `_default/{list,single}.html`, `news/{list,single}.html` | Page templates. `news/list.html` lists the archived news articles. |
| `themes/kee/layouts/shortcodes/` | `highlight` (icon + text box, **overrides Hugo's built-in `highlight` shortcode**), `inline-svg`, `rawhtml`, `appLinks`. |
| `svg/` | SVG icons read at build time by `highlight` and `inline-svg` via `readFile "svg/<name>.svg"` (path relative to the project root). |
| `themes/kee/static/` | Bootstrap CSS/JS, `kee.css`, fonts, images, `rid.js`, `deleteAccount.js`. |
| `static/` | Legacy images under `/img/` used by old news posts, and `kee-vault-launch-config.json`. |
| `content/` | Site pages. Also holds root-level non-page files copied to the output as-is: `_redirects` (Netlify redirects), favicons, `manifest.json`, `browserconfig.xml`. |
| `content/news/` | ~50 archived KeeFox/Kee news posts (2010s). New news goes to the forum. |
| `public/`, `resources/_gen/` | Build output and Hugo's generated resource cache. `public/` is git-ignored. |

## Content conventions

- Almost all content files are `.md` with **`markup: HTML`** in front matter: the body is raw HTML, not Markdown. Shortcodes are used inside that HTML, usually with `{{% %}}` delimiters (e.g. `{{% highlight clock %}}...{{%/highlight%}}`).
- Front matter keys in use: `title`, `date`, `tags`, `markup`, `draft`, `slug`, `synopsis`, `recaptcha`.
- Several directories are "page groups" for transactional pages linked from emails and apps (`email-verification-*`, `email-unsubscribe-*`, `account-delete-confirmation`, `keevault/`). Their URLs are relied upon externally: **do not change any output URL**.

## Things that must not break

- **CSP hashes.** `netlify.toml` allows the inline `<script>` blocks in `baseof.html` by SHA-256 hash. Any change to the bytes inside an inline `<script>` (including whitespace) breaks them in production. If a script must change, recompute the hash and update `netlify.toml`.
- **Production-only output.** The Matomo/rid scripts and `INDEX, FOLLOW` robots meta are emitted only when building for production (detected via `getenv "HUGO_ENV"`; deliberately **not** `hugo.IsProduction`, because plain `hugo` defaults to the production environment, which would turn analytics and INDEX on for Netlify deploy previews and branch deploys). Non-production builds must emit `NOINDEX, NOFOLLOW`.
- **URLs and redirects.** News permalinks, `_redirects`, favicons and `manifest.json` must keep their paths.

## Building

Hugo is not installed system-wide. Install a standalone binary from https://github.com/gohugoio/hugo/releases (the standard, non-extended build is enough; the site uses no Sass or image processing).

```sh
hugo server                         # local dev, non-production output
HUGO_ENV=production hugo            # production build into public/
```

Netlify uses the Hugo version set by `HUGO_VERSION` in `[build.environment]` of `netlify.toml` (currently 0.172.2); keep it in step with the version you test locally and with `min_version` in `themes/kee/theme.toml`. `.hugo_build.lock` is a build artefact and is git-ignored.

To check that a change has not altered the site, build before and after into separate directories (`hugo -d <dir>`) with `HUGO_ENV=production` and compare them with `diff -r`. Expect differences only in anything you changed on purpose. Known differences against the Hugo 0.110 output (all accepted): the `generator` meta tag; the Open Graph / schema.org / Twitter card meta tags (the embedded partials of newer Hugo emit different markup and now fill in `description` from the page summary); RSS (`index.xml`) and sitemap formatting, ordering and item descriptions; whitespace; and taxonomy term pages (`/tags/<term>/`), whose title and `<h1>` are now capitalised (e.g. `Keefox`, previously `keefox`). Page body content, links, URLs and inline scripts are otherwise unchanged.

## Git

- `master` is the main branch.
- The working tree may show sandbox placeholder files (`.bashrc`, `.mcp.json`, `.vscode`, etc.) as untracked. Never stage them: stage files by name.
